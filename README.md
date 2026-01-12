# Документация по структуре проекта

## Структура директории `src/`

```
src/
├── main.go              # Точка входа приложения
├── node/                # Пакет для работы с Raft узлами
│   ├── node.go         # Инициализация и конфигурация Raft
│   └── storage.go      # Key-Value хранилище и FSM (Finite State Machine)
└── server/             # HTTP API сервер
    ├── http.go         # HTTP handlers и роутинг
    └── http_test.go    # Тесты для HTTP API
```

---

# src/main.go

## Назначение
**Точка входа приложения** - главный файл, который запускает весь процесс:
- Парсит аргументы командной строки
- Инициализирует Raft узел
- Запускает HTTP сервер
- Обрабатывает присоединение к кластеру

## Детальный разбор кода

### Импорты
```go
package main

import (
    "fmt"      // Форматирование строк
    "log"      // Стандартное логирование
    "os"       // Работа с операционной системой (аргументы командной строки)
    "time"     // Работа со временем (для задержек)

    "github.com/jessevdk/go-flags"  // Библиотека для парсинга флагов командной строки

    "go-raft/src/node"    // Наш пакет с логикой Raft узла
    "go-raft/src/server"  // Наш пакет с HTTP API
)
```

### Структура Opts - аргументы командной строки
```go
type Opts struct {
    BindAddress string `long:"bind" env:"BIND" default:"127.0.0.1:3000" description:"ip:port to bind for a node"`
    // Адрес, на котором узел будет слушать Raft протокол
    // --bind 127.0.0.1:4001 или переменная окружения BIND

    JoinAddress string `long:"join" env:"JOIN" default:"" description:"ip:port to join for a node"`
    // HTTP адрес лидера кластера для присоединения нового узла
    // --join http://127.0.0.1:4001/cluster/join/ или переменная окружения JOIN

    Bootstrap bool `long:"bootstrap" env:"BOOTSTRAP" description:"bootstrap a cluster"`
    // Флаг для создания нового кластера (первый узел)
    // --bootstrap или переменная окружения BOOTSTRAP=true

    DataDir string `long:"datadir" env:"DATA_DIR" default:"/tmp/data/" description:"Where to store system data"`
    // Директория для хранения данных Raft (логи, снимки)
    // --datadir /tmp/node1/ или переменная окружения DATA_DIR
}
```

### Функция main() - главная точка входа
```go
func main() {
    // Шаг 1: Создание парсера аргументов командной строки
    var opts Opts
    p := flags.NewParser(&opts, flags.Default)
    if _, err := p.ParseArgs(os.Args[1:]); err != nil {
        log.Panicln(err)  // Выход с ошибкой при неправильных аргументах
    }

    // Шаг 2: Логирование используемой директории для данных
    log.Printf("[INFO] '%s' is used to store files of the node", opts.DataDir)

    // Шаг 3: Создание конфигурации для Raft узла
    config := node.Config{
        BindAddress:    opts.BindAddress,    // Адрес для Raft протокола
        NodeIdentifier: opts.BindAddress,    // Уникальный ID узла (используется адрес)
        JoinAddress:    opts.JoinAddress,    // Адрес лидера для присоединения
        DataDir:        opts.DataDir,        // Директория для данных
        Bootstrap:      opts.Bootstrap,      // Создать новый кластер?
    }

    // Шаг 4: Инициализация Raft узла и хранилища
    storage, err := node.NewRStorage(&config)
    if err != nil {
        log.Panic(err)  // Выход при ошибке инициализации
    }

    // Шаг 5: Логирование успешного запуска узла
    msg := fmt.Sprintf("[INFO] Started node=%s", storage.RaftNode)
    log.Println(msg)

    // Шаг 6: Запуск горутины для периодического вывода статуса узла
    go printStatus(storage)
    // Эта горутина будет работать в фоне и каждые 2 секунды выводить статус

    // Шаг 7: Присоединение к существующему кластеру (если указан JoinAddress)
    if config.JoinAddress != "" {
        // Бесконечный цикл попыток присоединения
        for 1 == 1 {
            time.Sleep(time.Second * 1)  // Пауза 1 секунда между попытками
            
            err := storage.JoinCluster(config.JoinAddress)
            if err != nil {
                // Ошибка присоединения - выводим в лог и пробуем снова
                log.Printf("[ERROR] Can't join the cluster: %+v", err)
            } else {
                // Успешное присоединение - выходим из цикла
                break
            }
        }
    }

    // Шаг 8: Запуск HTTP сервера (блокирующий вызов - программа работает до остановки)
    server.RunHTTPServer(storage)
    // После этого вызова программа будет работать, пока не будет остановлена
}
```

### Функция printStatus() - вывод статуса узла
```go
func printStatus(s *node.RStorage) {
    for 1 == 1 {  // Бесконечный цикл
        // Вывод текущего состояния узла и адреса лидера
        log.Printf("[DEBUG] state=%s leader=%s", 
            s.RaftNode.State(),   // Leader, Follower или Candidate
            s.RaftNode.Leader())  // Адрес текущего лидера кластера
        
        time.Sleep(time.Second * 2)  // Пауза 2 секунды перед следующим выводом
    }
}
```

---

# src/node/node.go

## Назначение
**Инициализация и управление Raft узлом:**
- Создание и настройка Raft конфигурации
- Настройка транспорта для связи между узлами
- Создание хранилищ для логов и снимков
- Управление кластером (добавление узлов, присоединение)

## Детальный разбор кода

### Структура Config - конфигурация узла
```go
type Config struct {
    BindAddress    string  // Сетевой адрес для Raft протокола (например, "127.0.0.1:4001")
    NodeIdentifier string  // Уникальный идентификатор узла в кластере
    JoinAddress    string  // HTTP адрес лидера для присоединения к кластеру
    DataDir        string  // Директория для хранения данных Raft (логи, снимки)
    Bootstrap      bool    // Флаг создания нового кластера (true = первый узел)
}
```

### Функция NewRStorage() - создание нового Raft узла
```go
func NewRStorage(config *Config) (*RStorage, error) {
    // Шаг 1: Инициализация структуры хранилища
    rstorage := RStorage{
        storage: map[string]string{},  // Пустое key-value хранилище
        config:  *config,              // Сохранение конфигурации
    }

    // Шаг 2: Создание директории для данных, если её нет
    if err := os.MkdirAll(config.DataDir, 0700); err != nil {
        // 0700 = права доступа: владелец может читать/писать/выполнять
        return nil, err
    }

    // Шаг 3: Создание логгера для Raft (используется hclog вместо стандартного log)
    logger := hclog.New(&hclog.LoggerOptions{
        Name:  "raft",      // Имя логгера (будет в каждом сообщении)
        Level: hclog.Debug, // Уровень логирования (Debug = все сообщения)
    })

    // Шаг 4: Создание конфигурации Raft с настройками по умолчанию
    raftConfig := raft.DefaultConfig()
    raftConfig.LocalID = raft.ServerID(config.NodeIdentifier)  // Уникальный ID узла
    raftConfig.Logger = logger                                   // Логгер для Raft

    // Шаг 5: Создание транспорта для сетевого взаимодействия
    transport, err := raftTransport(config.BindAddress)
    if err != nil {
        return nil, err
    }
    // Transport обеспечивает TCP соединение между узлами для:
    // - Heartbeat сообщений от лидера
    // - AppendEntries для репликации логов
    // - RequestVote для выборов лидера

    // Шаг 6: Создание хранилища для снимков состояния (snapshots)
    snapshotStore, err := raft.NewFileSnapshotStore(config.DataDir, 1, os.Stdout)
    if err != nil {
        return nil, err
    }
    // Snapshots - это снимки состояния хранилища в определенный момент времени
    // Используются для быстрого восстановления и уменьшения размера логов

    // Шаг 7: Создание хранилища для логов Raft (BoltDB)
    logStore, err := rbolt.NewBoltStore(filepath.Join(config.DataDir, "raft-log.bolt"))
    if err != nil {
        return nil, err
    }
    // LogStore хранит все записи лога Raft (команды для FSM)
    // BoltDB - это embedded база данных на основе B+ деревьев

    // Шаг 8: Создание стабильного хранилища (метаданные Raft)
    stableStore, err := rbolt.NewBoltStore(filepath.Join(config.DataDir, "raft-stable.bolt"))
    if err != nil {
        return nil, err
    }
    // StableStore хранит метаданные:
    // - Текущий term (номер выбора лидера)
    // - За кого узел проголосовал в последних выборах
    // - Индекс последнего применённого лога

    // Шаг 9: Создание экземпляра Raft
    raftNode, err := raft.NewRaft(
        raftConfig,      // Конфигурация
        &rstorage,       // FSM (Finite State Machine) - наше хранилище
        logStore,        // Хранилище логов
        stableStore,     // Стабильное хранилище метаданных
        snapshotStore,   // Хранилище снимков
        transport,       // Транспорт для сети
    )
    if err != nil {
        return nil, err
    }

    // Шаг 10: Bootstrap кластера (если это первый узел)
    if config.Bootstrap {
        configuration := raft.Configuration{
            Servers: []raft.Server{
                {
                    ID:      raftConfig.LocalID,           // ID этого узла
                    Address: transport.LocalAddr(),        // Адрес этого узла
                },
            },
        }
        raftNode.BootstrapCluster(configuration)
        // Это создает начальную конфигурацию кластера с одним узлом
        // Только первый узел должен использовать bootstrap
    }

    // Шаг 11: Сохранение экземпляра Raft в структуре хранилища
    rstorage.RaftNode = raftNode

    return &rstorage, nil
}
```

### Функция raftTransport() - создание TCP транспорта
```go
func raftTransport(bindAddr string) (*raft.NetworkTransport, error) {
    // Разбор сетевого адреса (например, "127.0.0.1:4001")
    address, err := net.ResolveTCPAddr("tcp", bindAddr)
    if err != nil {
        return nil, err
    }

    // Создание логгера для транспорта
    logger := hclog.New(&hclog.LoggerOptions{
        Name:  "raft-transport",
        Level: hclog.Debug,
    })

    // Создание TCP транспорта для Raft
    transport, err := raft.NewTCPTransportWithLogger(
        bindAddr,      // Адрес для прослушивания
        address,       // Разобранный адрес
        3,             // MaxPool - максимальное количество соединений в пуле
        10*time.Second, // Timeout - таймаут для операций
        logger,        // Логгер
    )
    if err != nil {
        return nil, err
    }

    return transport, nil
}
```

### Функция GetClusterServers() - получение списка узлов кластера
```go
func (s *RStorage) GetClusterServers() ([]raft.Server, error) {
    // Асинхронное получение конфигурации кластера
    confugurationFuture := s.RaftNode.GetConfiguration()
    
    // Ожидание завершения операции и проверка ошибки
    if err := confugurationFuture.Error(); err != nil {
        log.Printf("[ERROR] Reading Raft configuration error: %+v", err)
        return nil, err
    }

    // Возврат списка серверов в кластере
    return confugurationFuture.Configuration().Servers, nil
}
```

### Функция AddVoter() - добавление нового узла в кластер
```go
func (s *RStorage) AddVoter(address string) error {
    log.Printf("[INFO] trying to add new voter at [%s] to the cluster", address)
    
    // Асинхронное добавление нового voter (голосующего узла) в кластер
    // Параметры:
    // - raft.ServerID(address) - ID нового узла (используется адрес)
    // - raft.ServerAddress(address) - сетевой адрес нового узла
    // - 0, 0 - индексы (устаревшие параметры, можно игнорировать)
    addFuture := s.RaftNode.AddVoter(raft.ServerID(address), raft.ServerAddress(address), 0, 0)
    
    // Ожидание завершения и проверка ошибки
    if err := addFuture.Error(); err != nil {
        log.Printf("[ERROR] cant join to the cluster: %v", err)
        return err
    }
    return nil
}
// Эта функция должна вызываться только на лидере!
```

### Функция JoinCluster() - присоединение к кластеру
```go
func (s *RStorage) JoinCluster(leaderHTTPAddress string) error {
    // Проверка: уже ли узел в кластере?
    servers, err := s.GetClusterServers()
    alreadyInCluster := (err == nil && len(servers) > 1)
    if alreadyInCluster {
        log.Printf("[INFO] Node already in the cluster, skipping /cluster/join/ POST request to the leader")
        return nil  // Уже в кластере, ничего делать не нужно
    }

    // Создание JSON тела запроса с адресом этого узла
    body, err := json.Marshal(map[string]string{"address": s.config.BindAddress})
    if err != nil {
        return err
    }

    // HTTP POST запрос к лидеру для присоединения
    resp, err := http.Post(
        fmt.Sprintf("http://%s/cluster/join/", leaderHTTPAddress),  // URL лидера
        "application-type/json",  // Content-Type (опечатка: должно быть application/json)
        bytes.NewReader(body),    // Тело запроса
    )
    if err != nil {
        return err
    }
    
    // Проверка статус кода ответа
    if resp.StatusCode != 200 {
        return fmt.Errorf("Leader status code is not 200: %v", resp.StatusCode)
    }
    defer resp.Body.Close()  // Закрытие тела ответа

    return nil
}
```

---

# src/node/storage.go

## Назначение
**Реализация Key-Value хранилища и интерфейсов Raft FSM:**
- Хранение данных (map[string]string)
- Реализация FSM (Finite State Machine) для Raft
- Применение команд из лога Raft
- Создание и восстановление снимков состояния

## Детальный разбор кода

### Структура RStorage - основное хранилище
```go
type RStorage struct {
    mutex    sync.Mutex      // Мьютекс для защиты от гонок данных
    storage  map[string]string  // Само key-value хранилище (в памяти)
    RaftNode *raft.Raft      // Указатель на экземпляр Raft
    config   Config          // Конфигурация узла
}
// Эта структура реализует интерфейсы:
// - raft.FSM (Finite State Machine)
// - raft.FSMSnapshot (для снимков состояния)
```

### Функция Get() - чтение значения
```go
func (s *RStorage) Get(key string) string {
    return s.storage[key]  // Простое чтение из map
}
// ВАЖНО: Это операция чтения, не требует репликации
// Можно вызывать на любом узле (не только на лидере)
// Если ключа нет, вернется пустая строка ""
```

### Функция Set() - запись значения
```go
func (s *RStorage) Set(key string, value string) error {
    // ВАЖНО: Только лидер может записывать данные!
    if s.RaftNode.State() != raft.Leader {
        return fmt.Errorf("Only leader can write to the storage")
    }

    // Блокировка мьютекса для защиты от гонок данных
    s.mutex.Lock()
    defer s.mutex.Unlock()  // Разблокировка при выходе из функции

    // Создание команды для лога Raft
    event := &logEvent{
        Type:  "set",    // Тип операции
        Key:   key,      // Ключ
        Value: value,    // Значение
    }
    
    // Сериализация команды в JSON
    data, err := json.Marshal(event)
    if err != nil {
        return err
    }

    // Применение команды через Raft (асинхронная операция)
    timeout := time.Second * 5
    _ = s.RaftNode.Apply(data, timeout)
    // Apply отправляет команду в лог Raft
    // После того, как большинство узлов зафиксирует запись,
    // команда будет применена на всех узлах через метод Apply() ниже

    return nil
}
```

### Структура logEvent - команда в логе
```go
type logEvent struct {
    Type  string  // Тип операции ("set", может быть расширено "delete", "update" и т.д.)
    Key   string  // Ключ для операции
    Value string  // Значение (для операций записи)
}
```

### Функция Apply() - применение команд из лога Raft
```go
func (s *RStorage) Apply(logEntry *raft.Log) interface{} {
    // Этот метод вызывается Raft для применения записей из лога
    // Вызывается на ВСЕХ узлах после того, как запись зафиксирована
    
    log.Println("[DEBUG] Applying a new log entry to the store")

    // Десериализация команды из лога
    var event logEvent
    if err := json.Unmarshal(logEntry.Data, &event); err != nil {
        log.Println("[ERROR] Can't read Raft log event")
    }

    // Обработка команды "set"
    if event.Type == "set" {
        log.Printf("[DEBUG] set operation received key=%s value=%s", event.Key, event.Value)
        
        // Блокировка для безопасного изменения хранилища
        s.mutex.Lock()
        defer s.mutex.Unlock()
        
        // Применение операции: сохранение значения в хранилище
        s.storage[event.Key] = event.Value
        return nil
    }

    // Неизвестный тип операции
    log.Printf("Unknown Raft log event type: %s", event.Type)
    return nil
}
// ВАЖНО: Этот метод вызывается на ВСЕХ узлах в одинаковом порядке
// Это гарантирует, что все узлы имеют одинаковое состояние
```

### Структура fsmSnapshot - снимок состояния
```go
type fsmSnapshot struct {
    storage map[string]string  // Копия всего хранилища в момент снимка
}
```

### Функция Snapshot() - создание снимка состояния
```go
func (s *RStorage) Snapshot() (raft.FSMSnapshot, error) {
    // Raft периодически вызывает этот метод для создания снимка состояния
    // Снимки используются для:
    // - Быстрого восстановления узла
    // - Уменьшения размера логов (старые логи можно удалить после снимка)
    
    log.Println("[DEBUG] Snapshot")
    
    // Блокировка для безопасного чтения
    s.mutex.Lock()
    defer s.mutex.Unlock()

    // Создание копии всего хранилища
    storageCopy := map[string]string{}
    for k, v := range s.storage {
        storageCopy[k] = v  // Копирование каждого ключа-значения
    }

    // Возврат снимка
    return &fsmSnapshot{storage: storageCopy}, nil
}
```

### Функция Restore() - восстановление из снимка
```go
func (s *RStorage) Restore(serialized io.ReadCloser) error {
    // Этот метод вызывается при восстановлении узла из снимка
    // Например, когда узел перезапускается после падения
    
    log.Println("[DEBUG] Restore")
    
    // Десериализация снимка из потока данных
    var snapshot fsmSnapshot
    if err := json.NewDecoder(serialized).Decode(&snapshot); err != nil {
        return err
    }

    // Восстановление состояния: замена всего хранилища данными из снимка
    s.storage = snapshot.storage
    return nil
}
```

### Функция Persist() - сохранение снимка на диск
```go
func (f *fsmSnapshot) Persist(sink raft.SnapshotSink) error {
    // Этот метод вызывается Raft для сохранения снимка на диск
    // sink - это поток для записи данных снимка
    
    log.Println("[DEBUG] Persist")

    // Функция для сериализации и записи снимка
    err := func() error {
        // Сериализация снимка в JSON
        snapshotBytes, err := json.Marshal(f)
        if err != nil {
            return err
        }

        // Запись данных в поток
        if _, err := sink.Write(snapshotBytes); err != nil {
            return err
        }

        // Закрытие потока (сохранение на диск)
        err = sink.Close()
        if err != nil {
            return err
        }

        return nil
    }()

    // Если произошла ошибка, отменяем снимок
    if err != nil {
        sink.Cancel()  // Отмена сохранения
        return err
    }

    return nil
}
```

### Функция Release() - освобождение ресурсов снимка
```go
func (f *fsmSnapshot) Release() {
    // Этот метод вызывается после успешного сохранения снимка
    // Используется для освобождения ресурсов (в нашем случае ничего не нужно)
    log.Println("[DEBUG] Release")
}
```

---

# src/server/http.go

## Назначение
**HTTP API сервер для работы с хранилищем:**
- REST API для чтения и записи значений
- API для присоединения узлов к кластеру
- Роутинг через Gin framework

## Детальный разбор кода

### Структура joinData - данные для присоединения
```go
type joinData struct {
    Address string `json:"address"`  // Raft адрес узла, который хочет присоединиться
}
// Используется в POST /cluster/join/
```

### Функция joinView() - обработчик присоединения узла
```go
func joinView(storage *node.RStorage) func(*gin.Context) {
    // Возвращает функцию-обработчик для Gin роутера
    // Это замыкание (closure), которое имеет доступ к storage
    
    view := func(c *gin.Context) {
        // c - это контекст запроса от Gin
        
        // Парсинг JSON тела запроса
        var data joinData
        err := c.BindJSON(&data)
        if err != nil {
            log.Printf("[ERROR] Reading POST data error: %+v", err)
            c.JSON(503, gin.H{})  // Возврат ошибки 503 Service Unavailable
            return
        }

        // Добавление нового узла в кластер (только лидер может это сделать)
        err = storage.AddVoter(data.Address)
        if err != nil {
            c.JSON(503, gin.H{})  // Ошибка добавления
        } else {
            c.JSON(200, gin.H{})  // Успешное добавление
        }
    }
    return view
}
// Используется для: POST /cluster/join/
// Пример запроса:
// POST /cluster/join/
// Body: {"address": "127.0.0.1:4002"}
```

### Функция getKeyView() - получение значения по ключу
```go
func getKeyView(storage *node.RStorage) func(*gin.Context) {
    view := func(c *gin.Context) {
        // Получение ключа из URL параметра
        key := c.Param("key")
        // Например, для /keys/my-key/ параметр key = "my-key"
        
        // Возврат значения в JSON формате
        c.JSON(200, gin.H{
            "value": storage.Get(key),  // Чтение из хранилища
        })
    }
    return view
}
// Используется для: GET /keys/:key/
// Пример: GET /keys/test-key/ → {"value": "test-value"}
```

### Структура setKeyData - данные для записи
```go
type setKeyData struct {
    Value string `json:"value"`  // Значение для сохранения
}
```

### Функция setKeyView() - установка значения
```go
func setKeyView(storage *node.RStorage) func(*gin.Context) {
    view := func(c *gin.Context) {
        // Получение ключа из URL
        key := c.Param("key")
        
        // Парсинг JSON тела запроса
        var data setKeyData
        err := c.BindJSON(&data)
        if err != nil {
            log.Printf("[ERROR] Reading POST data error: %+v", err)
            c.JSON(503, gin.H{})  // Ошибка парсинга
            return
        }

        // Запись в хранилище через Raft
        err = storage.Set(key, data.Value)
        if err != nil {
            // Ошибка (например, узел не лидер)
            c.JSON(503, gin.H{
                "code":  "some_code",
                "error": fmt.Sprintf("%+v", err),
            })
        } else {
            // Успешная запись
            c.JSON(200, gin.H{
                "value": data.Value,  // Возврат сохраненного значения
            })
        }
    }
    return view
}
// Используется для: POST /keys/:key/
// Пример запроса:
// POST /keys/my-key/
// Body: {"value": "my-value"}
// Ответ: {"value": "my-value"}
```

### Функция setupRouter() - настройка HTTP роутинга
```go
func setupRouter(raftNode *node.RStorage) *gin.Engine {
    // Создание роутера Gin с настройками по умолчанию
    router := gin.Default()
    // gin.Default() включает:
    // - Recovery middleware (восстановление после паники)
    // - Logger middleware (логирование запросов)

    // Регистрация маршрутов:
    router.POST("/cluster/join/", joinView(raftNode))      // Присоединение узла
    router.GET("/keys/:key/", getKeyView(raftNode))        // Чтение значения
    router.POST("/keys/:key/", setKeyView(raftNode))       // Запись значения

    return router
}
```

### Функция RunHTTPServer() - запуск HTTP сервера
```go
func RunHTTPServer(raftNode *node.RStorage) {
    // Настройка роутера
    router := setupRouter(raftNode)
    
    // Запуск HTTP сервера (блокирующий вызов)
    router.Run()  // По умолчанию слушает на 0.0.0.0:8080
    // После этого вызова программа будет обслуживать HTTP запросы
    // до тех пор, пока не будет остановлена
}
```

---

# src/server/http_test.go

## Назначение
**Unit-тесты для HTTP API:**
- Тестирование чтения значений
- Тестирование записи через HTTP API
- Использование httptest для имитации HTTP запросов

## Детальный разбор кода

### Инициализация тестового узла (функция init())
```go
func init() {
    // init() вызывается один раз перед запуском всех тестов
    raftNode = getLeaderNode()  // Создание тестового Raft узла
}
// Эта функция выполняется автоматически при импорте пакета для тестирования
```

### Функция setupNode() - создание тестового узла
```go
func setupNode() *node.RStorage {
    // Использование временной директории (Windows-совместимо)
    dataDir := filepath.Join(os.TempDir(), "test_node")
    os.RemoveAll(dataDir)  // Очистка перед тестом (на случай предыдущих запусков)

    // Конфигурация тестового узла
    config := node.Config{
        BindAddress:    "127.0.0.1:6666",  // Тестовый адрес
        NodeIdentifier: "127.0.0.1:6666",  // ID узла
        JoinAddress:    "127.0.0.1:6666",  // Не используется в тестах
        DataDir:        dataDir,           // Временная директория
        Bootstrap:      true,              // Создать новый кластер
    }
    
    // Создание узла
    storage, err := node.NewRStorage(&config)
    if err != nil {
        log.Panic(err)  // Паника при ошибке
    }
    return storage
}
```

### Функция performRequest() - имитация HTTP запроса
```go
func performRequest(r http.Handler, method, path string, body io.Reader) *httptest.ResponseRecorder {
    // Создание HTTP запроса
    req, _ := http.NewRequest(method, path, body)
    req.Header.Set("Content-Type", "application/json")
    
    // ResponseRecorder - это mock для записи ответа сервера
    w := httptest.NewRecorder()
    
    // Выполнение запроса (без реального HTTP сервера!)
    r.ServeHTTP(w, req)
    
    return w  // Возврат записи ответа для проверки
}
// httptest позволяет тестировать HTTP handlers без запуска реального сервера
```

### Функция assertValue() - проверка значения в ответе
```go
func assertValue(t *testing.T, w *httptest.ResponseRecorder, expectedValue string) {
    // Проверка HTTP статус кода (должен быть 200 OK)
    assert.Equal(t, http.StatusOK, w.Code, "Response code should be 200")

    // Парсинг JSON ответа
    var response map[string]string
    json.Unmarshal([]byte(w.Body.String()), &response)
    
    // Извлечение значения
    value, _ := response["value"]
    
    // Проверка соответствия ожидаемому значению
    assert.Equal(t, expectedValue, value, "Values should be equal")
}
```

### Функция getLeaderNode() - получение узла-лидера
```go
func getLeaderNode() *node.RStorage {
    // Создание нового узла
    raftNode := setupNode()
    startedAt := time.Now().Unix()
    
    // Ожидание, пока узел станет лидером
    for true == true {
        if raftNode.RaftNode.State() == raft.Leader {
            break  // Узел стал лидером - выходим
        }
        
        time.Sleep(time.Millisecond * 100)  // Пауза 100мс
        
        // Таймаут: если за 5 секунд узел не стал лидером - паника
        if time.Now().Unix()-startedAt > 5 {
            log.Panicln("Node can't become a leader!")
        }
    }
    return raftNode
}
// Для одиночного узла он автоматически становится лидером
// Но нужно подождать завершения процесса выборов
```

### Тест TestGetValue() - тест чтения значений
```go
func TestGetValue(t *testing.T) {
    // Получение роутера
    router := setupRouter(raftNode)
    testKey := "test-key"
    testValue := "test-value"
    url := fmt.Sprintf("/keys/%s/", testKey)

    // Шаг 1: Проверка, что хранилище пустое
    assert.Equal(t, "", raftNode.Get(testKey), "KV storage must be empty before the test")

    // Шаг 2: GET запрос для пустого ключа (должен вернуть пустую строку)
    w := performRequest(router, "GET", url, nil)
    assertValue(t, w, "")

    // Шаг 3: Запись значения напрямую через Raft (не через HTTP)
    err := raftNode.Set(testKey, testValue)
    assert.Nil(t, err, "Can't write to the node")
    time.Sleep(time.Millisecond * 100)  // Ждем применения команды
    
    // Шаг 4: GET запрос снова (должен вернуть записанное значение)
    w = performRequest(router, "GET", url, nil)
    assertValue(t, w, testValue)
}
// Тест проверяет:
// 1. Пустое хранилище возвращает пустую строку
// 2. После записи через Raft значение доступно через HTTP API
```

### Тест TestSetValueViaHTTP() - тест записи через HTTP
```go
func TestSetValueViaHTTP(t *testing.T) {
    router := setupRouter(raftNode)
    testKey := "test-key2"
    testValue := "test-value2"
    url := fmt.Sprintf("/keys/%s/", testKey)

    // Шаг 1: Проверка, что ключ не существует
    assert.Equal(t, "", raftNode.Get(testKey), "KV storage must be empty before the test")

    // Шаг 2: GET запрос (должен вернуть пустую строку)
    w := performRequest(router, "GET", url, nil)
    assertValue(t, w, "")

    // Шаг 3: POST запрос для записи значения
    jsonStr := []byte(fmt.Sprintf("{\"value\": \"%s\"}", testValue))
    w = performRequest(router, "POST", url, bytes.NewBuffer(jsonStr))

    time.Sleep(time.Millisecond * 100)  // Ждем применения через Raft

    // Шаг 4: GET запрос снова (должен вернуть записанное значение)
    w = performRequest(router, "GET", url, nil)
    assertValue(t, w, testValue)
}
// Тест проверяет:
// 1. Запись через HTTP API работает корректно
// 2. Записанное значение становится доступным для чтения
```

---

## Общая архитектура взаимодействия

```
┌─────────────────────────────────────────────────────────────┐
│                        main.go                               │
│  - Парсит аргументы                                         │
│  - Создает node.NewRStorage()                              │
│  - Запускает server.RunHTTPServer()                        │
└────────────┬────────────────────────────────────────────────┘
             │
             ├─────────────────┬──────────────────┐
             │                 │                  │
             ▼                 ▼                  ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │  node.go     │  │ storage.go   │  │  http.go     │
    │              │  │              │  │              │
    │ - Raft init  │  │ - KV store   │  │ - HTTP API   │
    │ - Transport  │  │ - FSM        │  │ - Routing    │
    │ - Join       │  │ - Snapshots  │  │ - Handlers   │
    └──────────────┘  └──────────────┘  └──────────────┘
```

## Потоки данных

1. **Запись значения:**
   ```
   HTTP POST → http.go (setKeyView) → storage.Set() → Raft.Apply() 
   → Raft репликация → storage.Apply() (на всех узлах) → обновление map
   ```

2. **Чтение значения:**
   ```
   HTTP GET → http.go (getKeyView) → storage.Get() → чтение из map
   ```

3. **Присоединение узла:**
   ```
   HTTP POST /cluster/join/ → http.go (joinView) → storage.AddVoter() 
   → Raft.AddVoter() → добавление в кластер
   ```
