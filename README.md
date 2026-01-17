# Документация проекта Elias-Fano

Полное техническое описание реализации алгоритма кодирования Элиаса-Фано с построчным разбором всех файлов проекта.

---

## Содержание

1. [Введение](#1-введение)
2. [Теоретическая база](#2-теоретическая-база)
3. [Построчный разбор файлов](#3-построчный-разбор-файлов)
   - [3.1 pom.xml](#31-pomxml)
   - [3.2 EliasFanoCompact.java](#32-eliasfanocompactjava)
   - [3.3 NaiveSortedLongs.java](#33-naivesortedlongsjava)
   - [3.4 Main.java](#34-mainjava)
   - [3.5 EliasFanoBenchmark.java](#35-eliasfanobenchmarkjava)
4. [Алгоритмы и структуры данных](#4-алгоритмы-и-структуры-данных)
5. [Примеры использования](#5-примеры-использования)
6. [Результаты бенчмарков](#6-результаты-бенчмарков)

---

## 1. Введение

### 1.1 Назначение проекта

Данный проект демонстрирует реализацию **кодирования Элиаса-Фано** (Elias-Fano encoding) — метода компактного представления монотонно возрастающих последовательностей целых чисел.

### 1.2 Область применения

Elias-Fano широко используется в:

| Область | Применение |
|---------|------------|
| **Поисковые системы** | Сжатие posting lists (списков документов, содержащих слово) |
| **Базы данных** | Компактные индексы для колоночных хранилищ |
| **Биоинформатика** | Геномные индексы, хранение позиций k-меров |
| **Графы** | Сжатое представление списков смежности |
| **Сетевой анализ** | Хранение IP-адресов, временных меток |

### 1.3 Сравнение с альтернативами

| Структура | Память | Доступ O(?) | Поиск O(?) | Особенности |
|-----------|--------|-------------|------------|-------------|
| `long[]` | 64 бит/элемент | O(1) | O(log n) | Максимальная скорость |
| **Elias-Fano** | ~2 бит/элемент | O(K) | O(K log n) | Минимальная память |
| Delta encoding | ~log(gap) бит | O(n) | O(n) | Только последовательный доступ |
| Golomb coding | ~1.5 бит/элемент | O(n) | O(n) | Сложная декомпрессия |

**Вывод**: Elias-Fano — оптимальный баланс между сжатием и произвольным доступом.

---

## 2. Теоретическая база

### 2.1 Принцип кодирования

Пусть дана монотонно возрастающая последовательность из `n` неотрицательных целых чисел с максимальным значением `max`.

Каждое число `v` разбивается на две части:

```
v = (hi << L) | lo
```

где:
- **L** = ⌊log₂(max/n)⌋ — количество "нижних" бит
- **lo** = v & ((1 << L) - 1) — младшие L бит
- **hi** = v >> L — старшие биты

### 2.2 Формула вычисления L

```
L = ⌊log₂(u/n)⌋
```

где `u = max + 1` — размер "вселенной" (universe).

**Интуиция**: L выбирается так, чтобы верхние части `hi` в среднем увеличивались на 1 между соседними элементами.

### 2.3 Хранение нижних битов

Нижние биты всех элементов упаковываются последовательно в массив `long[]`:

```
┌────────────────────────────────────────────────────────────────┐
│  L бит  │  L бит  │  L бит  │  L бит  │  L бит  │  L бит  │... │
│ elem[0] │ elem[1] │ elem[2] │ elem[3] │ elem[4] │ elem[5] │    │
└────────────────────────────────────────────────────────────────┘
          ↑                   ↑
   границы не выравниваются по 64 битам
```

**Размер**: ровно `n × L` бит.

### 2.4 Хранение верхних битов (унарное кодирование)

Верхние биты кодируются в BitSet с использованием **унарного кодирования**:

Для элемента с индексом `i` и верхней частью `hi`:
- Устанавливаем единицу в позицию `hi + i`

```
Пример: hi = [1, 2, 4, 6, 7] для i = [0, 1, 2, 3, 4]

Позиции единиц:
  i=0: 1+0 = 1
  i=1: 2+1 = 3
  i=2: 4+2 = 6
  i=3: 6+3 = 9
  i=4: 7+4 = 11

BitSet: 0 1 0 1 0 0 1 0 0 1 0 1
        0 1 2 3 4 5 6 7 8 9 10 11
```

**Свойство**: количество нулей перед i-й единицей равно `hi[i]`.

### 2.5 Операция select1

`select1(i)` — найти позицию i-й единицы в BitSet.

**Декодирование**:
```
pos = select1(i)
hi = pos - i
lo = readLower(i)
value = (hi << L) | lo
```

### 2.6 Оптимизация select1 с checkpoint'ами

Линейный поиск слишком медленный для больших n. Решение — сохранять позиции каждой K-й единицы:

```
oneCheckpointPos[0] = позиция 0-й единицы
oneCheckpointPos[1] = позиция 512-й единицы
oneCheckpointPos[2] = позиция 1024-й единицы
...
```

Теперь `select1(i)` ищет максимум K шагов от ближайшего checkpoint'а.

### 2.7 Асимптотическая сложность

| Операция | Сложность | Описание |
|----------|-----------|----------|
| Построение | O(n) | Один проход по данным |
| get(i) | O(K) | select1 + битовые операции |
| countLessThan(x) | O(K log n) | Бинарный поиск с get() |
| Память | O(n) бит | ~2n + n/K × 32 бит |

### 2.8 Теоретический минимум памяти

Информационно-теоретический минимум для хранения возрастающей последовательности:

```
log₂(C(u, n)) ≈ n × log₂(u/n) + O(n) бит
```

Elias-Fano использует:
```
n × L + 2n + checkpoints ≈ 2n + n × log₂(u/n) бит
```

Это **оптимально** с точностью до константы!

---

## 3. Построчный разбор файлов

### 3.1 pom.xml

Файл конфигурации Maven для управления зависимостями и сборкой проекта.

```xml
<?xml version="1.0" encoding="UTF-8"?>
```
**Строка 1**: XML-заголовок. Указывает версию XML (1.0) и кодировку файла (UTF-8).

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
```
**Строки 2-4**: Корневой элемент `<project>` с XML namespace'ами:
- `xmlns` — основной namespace Maven POM
- `xmlns:xsi` — namespace для XML Schema Instance
- `xsi:schemaLocation` — URL схемы для валидации XML

```xml
    <modelVersion>4.0.0</modelVersion>
```
**Строка 5**: Версия модели POM. Всегда `4.0.0` для Maven 2 и 3.

```xml
    <groupId>org.example</groupId>
    <artifactId>hasd-last</artifactId>
    <version>1.0-SNAPSHOT</version>
```
**Строки 7-9**: Координаты артефакта (уникальный идентификатор проекта):
- `groupId` — организация или группа проектов (обычно обратный домен)
- `artifactId` — имя проекта/модуля
- `version` — версия. `SNAPSHOT` означает "в разработке"

```xml
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <jmh.version>1.37</jmh.version>
    </properties>
```
**Строки 11-16**: Свойства проекта (переменные):
- `maven.compiler.source` — версия исходного кода Java (11)
- `maven.compiler.target` — версия байткода для компиляции (11)
- `project.build.sourceEncoding` — кодировка исходных файлов
- `jmh.version` — версия JMH, вынесена в переменную для удобства обновления

```xml
    <dependencies>
        <dependency>
            <groupId>org.openjdk.jmh</groupId>
            <artifactId>jmh-core</artifactId>
            <version>${jmh.version}</version>
        </dependency>
```
**Строки 18-23**: Первая зависимость — ядро JMH (Java Microbenchmark Harness):
- `${jmh.version}` — подстановка значения из properties
- Scope по умолчанию `compile` — доступна при компиляции и выполнении

```xml
        <dependency>
            <groupId>org.openjdk.jmh</groupId>
            <artifactId>jmh-generator-annprocess</artifactId>
            <version>${jmh.version}</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```
**Строки 24-29**: Вторая зависимость — генератор JMH для аннотаций:
- `scope=provided` — нужна только при компиляции, не включается в runtime
- Генерирует вспомогательный код для `@Benchmark` методов

```xml
</project>
```
**Строка 32**: Закрывающий тег проекта.

---

### 3.2 EliasFanoCompact.java

Основной класс, реализующий кодирование Элиаса-Фано.

#### Импорты и объявление класса

```java
package org.example;
```
**Строка 1**: Объявление пакета. Все классы в `src/main/java/org/example/` принадлежат этому пакету.

```java
import java.util.BitSet;
import java.util.List;
```
**Строки 3-4**: Импорты:
- `BitSet` — динамический битовый вектор для хранения upper bits
- `List` — интерфейс для приёма входной последовательности

```java
public class EliasFanoCompact {
```
**Строка 6**: Объявление публичного класса. Имя отражает назначение — компактное представление Elias-Fano.

#### Поля класса

```java
    private final int n;
```
**Строка 7**: Количество элементов в последовательности. `final` — неизменяемое после инициализации.

```java
    private final long max;
```
**Строка 8**: Максимальное значение в последовательности (последний элемент, т.к. отсортировано).

```java
    private final int L;
```
**Строка 9**: Количество "нижних" бит на каждый элемент. Ключевой параметр кодирования.

```java
    private final long lowerMask;
```
**Строка 10**: Битовая маска для извлечения L младших бит: `(1L << L) - 1`. Например, для L=3: `0b111 = 7`.

```java
    private final long[] lowerPacked;
```
**Строка 12**: Массив, содержащий упакованные нижние биты всех элементов. Каждый элемент занимает ровно L бит, границы не выравниваются.

```java
    private final BitSet upper;
```
**Строка 14**: Битовый вектор для верхних битов в унарном кодировании.

```java
    private static final int K = 512;
```
**Строка 16**: Константа — размер блока для checkpoint'ов. Каждые K элементов сохраняем позицию для ускорения select1. Значение 512 — компромисс между памятью и скоростью.

```java
    private final int[] oneCheckpointPos;
```
**Строка 17**: Массив позиций каждой K-й единицы в upper BitSet. Размер: ⌈n/K⌉.

#### Конструктор

```java
    public EliasFanoCompact(List<Long> seq) {
```
**Строка 19**: Конструктор принимает `List<Long>` — отсортированную последовательность.

```java
        validate(seq);
```
**Строка 20**: Вызов приватного метода валидации. Проверяет: не null, не пустой, все элементы неотрицательны, последовательность неубывающая.

```java
        this.n = seq.size();
```
**Строка 21**: Сохраняем размер последовательности.

```java
        this.max = seq.get(n - 1);
```
**Строка 22**: Максимум — последний элемент (последовательность отсортирована).

```java
        if (n == 0) throw new IllegalArgumentException("Sequence must be non-empty");
```
**Строка 24**: Дополнительная проверка (хотя validate уже проверяет). Защита от пустой последовательности.

```java
        long u = max + 1;
```
**Строка 26**: Размер "вселенной" — количество возможных значений от 0 до max включительно.

```java
        long div = Math.max(1L, u / n);
```
**Строка 27**: Среднее расстояние между элементами. `Math.max(1L, ...)` защищает от деления на 0 и случая когда u < n.

```java
        this.L = (div <= 1) ? 0 : (63 - Long.numberOfLeadingZeros(div));
```
**Строка 28**: Вычисление L = ⌊log₂(div)⌋:
- `Long.numberOfLeadingZeros(div)` — количество нулей слева в 64-битном представлении
- `63 - ...` — позиция старшего единичного бита = floor(log₂)
- Если div ≤ 1, используем L=0 (все биты идут в upper часть)

```java
        this.lowerMask = (L == 0) ? 0L : ((1L << L) - 1);
```
**Строка 29**: Создание маски из L единиц. Для L=0 маска пустая.

```java
        int totalLowerBits = n * L;
```
**Строка 31**: Общее количество бит в нижней части.

```java
        this.lowerPacked = new long[(totalLowerBits + 63) >>> 6];
```
**Строка 32**: Выделение массива для упакованных бит:
- `>>> 6` эквивалентно делению на 64
- `+ 63` обеспечивает округление вверх
- Формула: ⌈totalLowerBits / 64⌉

```java
        this.upper = new BitSet();
```
**Строка 34**: Создание пустого BitSet. Он динамически расширяется при set().

```java
        this.oneCheckpointPos = new int[(n + K - 1) / K];
```
**Строка 35**: Массив checkpoint'ов размером ⌈n/K⌉.

```java
        for (int i = 0; i < n; i++) {
```
**Строка 37**: Цикл по всем элементам для заполнения структуры.

```java
            long v = seq.get(i);
```
**Строка 38**: Получаем i-й элемент последовательности.

```java
            long lo = (L == 0) ? 0 : (v & lowerMask);
```
**Строка 40**: Извлекаем нижние L бит. Если L=0, нижняя часть пустая.

```java
            writeLower(i, lo);
```
**Строка 41**: Записываем нижние биты в упакованный массив (см. метод writeLower ниже).

```java
            long hi = (L == 0) ? v : (v >>> L);
```
**Строка 43**: Извлекаем верхние биты сдвигом вправо. Если L=0, всё значение идёт в hi.

```java
            long posLong = hi + (long) i;
```
**Строка 45**: Вычисляем позицию единицы в upper BitSet по формуле: pos = hi + i.

```java
            if (posLong > Integer.MAX_VALUE) {
                throw new IllegalArgumentException("upper bitvector too large for BitSet: pos=" + posLong);
            }
```
**Строки 46-48**: Проверка переполнения. Java BitSet использует int для индексов.

```java
            int pos = (int) posLong;
            upper.set(pos);
```
**Строки 49-50**: Устанавливаем единицу в позиции pos.

```java
            if (i % K == 0) {
                oneCheckpointPos[i / K] = pos;
            }
```
**Строки 52-54**: Каждые K элементов сохраняем позицию единицы для ускорения select1.

```java
        }
    }
```
**Строки 55-56**: Конец цикла и конструктора.

#### Геттеры

```java
    public int size() { return n; }
    public long max() { return max; }
    public int lowerBitsCount() { return L; }
```
**Строки 58-60**: Простые геттеры для основных параметров.

#### Метод get(i) — декодирование элемента

```java
    public long get(int i) {
```
**Строка 62**: Публичный метод для получения i-го элемента.

```java
        if (i < 0 || i >= n) throw new IndexOutOfBoundsException("Index: " + i + ", Size: " + n);
```
**Строка 63**: Проверка границ индекса.

```java
        int pos1 = select1(i);
```
**Строка 65**: Находим позицию i-й единицы в upper BitSet.

```java
        long hi = (long) pos1 - i;
```
**Строка 66**: Восстанавливаем верхние биты: hi = pos - i (обратная формула к pos = hi + i).

```java
        long lo = readLower(i);
```
**Строка 67**: Читаем нижние L бит из упакованного массива.

```java
        return (hi << L) | lo;
```
**Строка 69**: Собираем значение: value = hi × 2^L + lo.

```java
    }
```
**Строка 70**: Конец метода.

#### Метод countLessThan — бинарный поиск

```java
    public int countLessThan(long x) {
```
**Строка 72**: Возвращает количество элементов, строго меньших x.

```java
        int lo = 0, hi = n;
```
**Строка 73**: Инициализация границ поиска. `lo` включительно, `hi` исключительно.

```java
        while (lo < hi) {
```
**Строка 74**: Цикл бинарного поиска.

```java
            int mid = (lo + hi) >>> 1;
```
**Строка 75**: Вычисление середины. `>>> 1` вместо `/ 2` для защиты от переполнения (хотя для int это редко критично).

```java
            long v = get(mid);
```
**Строка 76**: Получаем элемент в середине. **Важно**: каждый вызов get() требует декомпрессии!

```java
            if (v < x) lo = mid + 1;
            else hi = mid;
```
**Строки 77-78**: Сужение диапазона поиска.

```java
        }
        return lo;
```
**Строки 79-80**: Возвращаем позицию первого элемента ≥ x, что равно количеству элементов < x.

```java
    }
```
**Строка 81**: Конец метода.

#### Метод approxBytes — оценка памяти

```java
    public long approxBytes() {
```
**Строка 83**: Возвращает приблизительный размер структуры в байтах.

```java
        long lowerBytes = (long) lowerPacked.length * 8;
```
**Строка 84**: Размер массива нижних бит. Каждый long = 8 байт.

```java
        long upperBytes = ((upper.length() + 63L) >>> 6) * 8;
```
**Строка 85**: Размер BitSet:
- `upper.length()` — позиция старшего установленного бита + 1
- Округляем до 64 бит и конвертируем в байты

```java
        long checkpointBytes = (long) oneCheckpointPos.length * 4;
```
**Строка 86**: Размер массива checkpoint'ов. Каждый int = 4 байта.

```java
        return lowerBytes + upperBytes + checkpointBytes;
```
**Строка 87**: Суммарный размер.

```java
    }
```
**Строка 88**: Конец метода.

#### Метод select1 — поиск i-й единицы

```java
    private int select1(int i) {
```
**Строка 90**: Приватный метод. Возвращает позицию i-й единицы (0-индексация).

```java
        int block = i / K;
        int offset = i % K;
```
**Строки 91-92**: Определяем блок checkpoint'а и смещение внутри блока.

```java
        int pos = oneCheckpointPos[block];
```
**Строка 94**: Начинаем с сохранённой позиции (block × K)-й единицы.

```java
        if (offset == 0) return pos;
```
**Строка 95**: Если ровно на границе блока — позиция уже известна.

```java
        for (int t = 0; t < offset; t++) {
            pos = upper.nextSetBit(pos + 1);
```
**Строки 97-98**: Линейный поиск следующих единиц. `nextSetBit(pos + 1)` находит первую единицу после позиции pos.

```java
            if (pos < 0) throw new IllegalStateException("select1 failed for i=" + i);
```
**Строка 99**: Защита от ошибки — единица должна быть найдена.

```java
        }
        return pos;
```
**Строки 100-101**: Возвращаем найденную позицию.

```java
    }
```
**Строка 102**: Конец метода.

#### Метод writeLower — запись нижних бит

```java
    private void writeLower(int idx, long value) {
```
**Строка 104**: Записывает L бит значения value в позицию idx.

```java
        if (L == 0) return;
```
**Строка 105**: Если L=0, нечего записывать.

```java
        int bitPos = idx * L;
```
**Строка 106**: Позиция первого бита в общем потоке бит.

```java
        int word = bitPos >>> 6;
```
**Строка 107**: Номер 64-битного слова (деление на 64).

```java
        int shift = bitPos & 63;
```
**Строка 108**: Смещение внутри слова (остаток от деления на 64).

```java
        lowerPacked[word] |= (value << shift);
```
**Строка 110**: Записываем биты в текущее слово. `|=` объединяет с существующими битами.

```java
        int spill = shift + L - 64;
```
**Строка 112**: Сколько бит "вылезло" за границу слова.

```java
        if (spill > 0) {
            lowerPacked[word + 1] |= (value >>> (L - spill));
        }
```
**Строки 113-115**: Если есть "перелив", записываем оставшиеся биты в следующее слово.

```java
    }
```
**Строка 116**: Конец метода.

#### Метод readLower — чтение нижних бит

```java
    private long readLower(int idx) {
```
**Строка 118**: Читает L бит из позиции idx.

```java
        if (L == 0) return 0;
```
**Строка 119**: Если L=0, возвращаем 0.

```java
        int bitPos = idx * L;
        int word = bitPos >>> 6;
        int shift = bitPos & 63;
```
**Строки 120-122**: Вычисляем позицию (аналогично writeLower).

```java
        long v = lowerPacked[word] >>> shift;
```
**Строка 124**: Читаем слово и сдвигаем нужные биты к младшим позициям.

```java
        int spill = shift + L - 64;
        if (spill > 0) {
            v |= (lowerPacked[word + 1] << (64 - shift));
        }
```
**Строки 126-129**: Если биты пересекают границу слова, добираем из следующего.

```java
        return v & lowerMask;
```
**Строка 130**: Маскируем лишние биты, оставляя только L младших.

```java
    }
```
**Строка 131**: Конец метода.

#### Метод validate — валидация входных данных

```java
    private static void validate(List<Long> seq) {
```
**Строка 133**: Статический метод проверки входной последовательности.

```java
        if (seq == null || seq.isEmpty()) throw new IllegalArgumentException("Sequence must be non-empty");
```
**Строка 134**: Проверка на null и пустоту.

```java
        long prev = -1;
```
**Строка 135**: Предыдущее значение для проверки упорядоченности. -1 меньше любого неотрицательного.

```java
        for (int i = 0; i < seq.size(); i++) {
            Long obj = seq.get(i);
```
**Строки 136-137**: Итерация по элементам.

```java
            if (obj == null) throw new IllegalArgumentException("null at " + i);
```
**Строка 138**: Проверка на null-элементы.

```java
            long v = obj;
```
**Строка 139**: Автораспаковка Long → long.

```java
            if (v < 0) throw new IllegalArgumentException("negative at " + i);
```
**Строка 140**: Проверка неотрицательности.

```java
            if (i > 0 && v < prev) throw new IllegalArgumentException("not non-decreasing at " + i);
```
**Строка 141**: Проверка неубывания (допускаются одинаковые соседние элементы).

```java
            prev = v;
        }
    }
}
```
**Строки 142-145**: Обновление prev и конец метода/класса.

---

### 3.3 NaiveSortedLongs.java

Простая реализация хранения отсортированных чисел в массиве для сравнения производительности.

```java
package org.example;
import java.util.Arrays;
```
**Строки 1-2**: Пакет и импорт для binarySearch.

```java
public class NaiveSortedLongs {
    private final long[] a;
```
**Строки 4-5**: Класс с единственным полем — массивом long.

```java
    public NaiveSortedLongs(long[] sorted) {
        this.a = sorted;
    }
```
**Строки 7-9**: Конструктор сохраняет ссылку на массив (не копирует!).

```java
    public long get(int i) { return a[i]; }
```
**Строка 11**: Прямой доступ к элементу. O(1), максимально быстро.

```java
    public int countLessThan(long x) {
        int pos = Arrays.binarySearch(a, x);
```
**Строки 13-14**: Бинарный поиск стандартной библиотеки.

```java
        if (pos >= 0) {
            while (pos > 0 && a[pos-1] == x) pos--;
            return pos;
```
**Строки 15-17**: Если элемент найден, ищем первое вхождение (для дубликатов).

```java
        } else {
            return -pos - 1;
        }
```
**Строки 18-20**: Если не найден, `Arrays.binarySearch` возвращает `-(insertion_point) - 1`. Преобразуем обратно.

```java
    }

    public long approxBytes() {
        return (long)a.length * 8;
    }
}
```
**Строки 23-26**: Размер в байтах: n элементов × 8 байт на long.

---

### 3.4 Main.java

Демонстрационный класс с проверкой корректности и сравнением размеров.

```java
package org.example;

import java.util.ArrayList;
import java.util.List;
import java.util.Random;
```
**Строки 1-5**: Пакет и импорты для работы со списками и генератором случайных чисел.

```java
public class Main {

    public static void main(String[] args) {
```
**Строки 7-9**: Точка входа приложения.

```java
        int n = 1_000_000;
        long max = 1_000_000_000L;
```
**Строки 10-11**: Параметры: 1 миллион элементов. Переменная max объявлена, но не используется напрямую.

```java
        List<Long> seq = new ArrayList<>(n);
        Random rnd = new Random(1);
```
**Строки 13-14**: Создание списка с начальной ёмкостью n. Генератор с фиксированным seed=1 для воспроизводимости.

```java
        long cur = 0;
        for (int i = 0; i < n; i++) {
            cur += rnd.nextInt(3) + 1;
            seq.add(cur);
        }
```
**Строки 16-20**: Генерация монотонной последовательности:
- Каждый следующий элемент больше предыдущего на 1-3
- Это создаёт "плотную" последовательность

```java
        long[] naiveArr = new long[n];
        for (int i = 0; i < n; i++) naiveArr[i] = seq.get(i);
```
**Строки 22-23**: Копирование в массив для NaiveSortedLongs.

```java
        System.out.println("Building structures...");
        EliasFanoCompact ef = new EliasFanoCompact(seq);
        NaiveSortedLongs naive = new NaiveSortedLongs(naiveArr);
```
**Строки 25-27**: Создание обеих структур данных.

```java
        System.out.println("n = " + n);
        System.out.println("max = " + ef.max());
        System.out.println();
```
**Строки 29-31**: Вывод базовой информации.

```java
        long naiveBytes = naive.approxBytes();
        long efBytes = ef.approxBytes();

        System.out.println("Naive long[] bytes: " + naiveBytes);
        System.out.println("Elias–Fano bytes:   " + efBytes);
        System.out.println();
```
**Строки 33-38**: Сравнение размеров в байтах.

```java
        System.out.printf("Naive bits/elem: %.2f%n", (naiveBytes * 8.0) / n);
        System.out.printf("EF bits/elem:    %.2f%n", (efBytes * 8.0) / n);
```
**Строки 40-41**: Вывод в битах на элемент. Ожидается ~64 для naive и ~2-3 для EF.

```java
        for (int i = 0; i < 10; i++) {
            int idx = rnd.nextInt(n);
            if (ef.get(idx) != naive.get(idx)) {
                throw new AssertionError("Mismatch at " + idx);
            }
        }
```
**Строки 43-48**: Проверка корректности на 10 случайных индексах.

```java
        System.out.println("\nOK: correctness check passed");
    }
}
```
**Строки 50-52**: Сообщение об успехе и конец программы.

---

### 3.5 EliasFanoBenchmark.java

JMH бенчмарки для измерения производительности.

#### Импорты

```java
package org.example.benchmark;

import org.example.EliasFanoCompact;
import org.example.NaiveSortedLongs;
import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.results.RunResult;
import org.openjdk.jmh.runner.Runner;
import org.openjdk.jmh.runner.RunnerException;
import org.openjdk.jmh.runner.options.Options;
import org.openjdk.jmh.runner.options.OptionsBuilder;

import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.Collection;

import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.concurrent.TimeUnit;
```
**Строки 1-20**: Импорты:
- Классы проекта (EliasFanoCompact, NaiveSortedLongs)
- JMH аннотации и классы для запуска
- I/O для сохранения результатов
- Стандартные коллекции

#### Аннотации класса

```java
@BenchmarkMode(Mode.AverageTime)
```
**Строка 22**: Режим измерения — среднее время выполнения операции.

```java
@OutputTimeUnit(TimeUnit.MICROSECONDS)
```
**Строка 23**: Единицы вывода — микросекунды.

```java
@Warmup(iterations = 3, time = 1, timeUnit = TimeUnit.SECONDS)
```
**Строка 24**: Прогрев: 3 итерации по 1 секунде. Даёт JIT-компилятору оптимизировать код.

```java
@Measurement(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
```
**Строка 25**: Измерение: 5 итераций по 1 секунде.

```java
@Fork(1)
```
**Строка 26**: Количество форков JVM. 1 = один новый процесс для изоляции.

```java
@State(Scope.Benchmark)
```
**Строка 27**: Состояние класса общее для всех потоков одного бенчмарка.

```java
public class EliasFanoBenchmark {
```
**Строка 28**: Объявление класса бенчмарка.

#### Параметры

```java
    @Param({"10000", "100000", "1000000", "10000000"})
    public int size;
```
**Строки 30-31**: Параметр размера. JMH запустит бенчмарк для каждого значения.

```java
    @Param({"dense", "sparse"})
    public String density;
```
**Строки 33-34**: Параметр плотности:
- `dense` — маленькие промежутки (1-3)
- `sparse` — большие промежутки (1-1000)

#### Поля состояния

```java
    public List<Long> sequence;
    public long[] naiveArray;
    public EliasFanoCompact ef;
    public NaiveSortedLongs naive;
    public int[] randomIndices;
    public long[] randomValues;
    public long maxValue;
```
**Строки 36-42**: Данные, подготавливаемые в setup():
- `sequence` — исходная последовательность
- `naiveArray` — копия для naive структуры
- `ef`, `naive` — тестируемые структуры
- `randomIndices` — случайные индексы для random access
- `randomValues` — случайные значения для поиска
- `maxValue` — максимальное значение

```java
    private static final int RANDOM_OPS = 1000;
    private static final long SEED = 42L;
```
**Строки 44-45**: Константы:
- 1000 операций в каждом бенчмарке
- Фиксированный seed для воспроизводимости

#### Метод setup

```java
    @Setup(Level.Trial)
    public void setup() {
```
**Строки 47-48**: Выполняется один раз перед всеми измерениями (Level.Trial).

```java
        Random rnd = new Random(SEED);
        sequence = new ArrayList<>(size);
```
**Строки 49-50**: Инициализация генератора и списка.

```java
        long cur = 0;
        if ("dense".equals(density)) {
            for (int i = 0; i < size; i++) {
                cur += rnd.nextInt(3) + 1;
                sequence.add(cur);
            }
        } else {
            for (int i = 0; i < size; i++) {
                cur += rnd.nextInt(1000) + 1;
                sequence.add(cur);
            }
        }
```
**Строки 52-63**: Генерация последовательности в зависимости от density:
- `dense`: шаг 1-3
- `sparse`: шаг 1-1000

```java
        maxValue = sequence.get(size - 1);
```
**Строка 65**: Сохраняем максимум для генерации случайных значений поиска.

```java
        naiveArray = new long[size];
        for (int i = 0; i < size; i++) {
            naiveArray[i] = sequence.get(i);
        }
```
**Строки 67-70**: Копирование в массив.

```java
        ef = new EliasFanoCompact(sequence);
        naive = new NaiveSortedLongs(naiveArray);
```
**Строки 72-73**: Создание тестируемых структур.

```java
        randomIndices = new int[RANDOM_OPS];
        for (int i = 0; i < RANDOM_OPS; i++) {
            randomIndices[i] = rnd.nextInt(size);
        }
```
**Строки 75-78**: Подготовка случайных индексов.

```java
        randomValues = new long[RANDOM_OPS];
        for (int i = 0; i < RANDOM_OPS; i++) {
            randomValues[i] = Math.abs(rnd.nextLong()) % (maxValue + 1);
        }
    }
```
**Строки 80-84**: Подготовка случайных значений для поиска. `Math.abs` и `%` обеспечивают диапазон [0, maxValue].

#### Бенчмарки построения

```java
    @Benchmark
    public EliasFanoCompact buildEliasFano() {
        return new EliasFanoCompact(sequence);
    }
```
**Строки 87-90**: Измерение времени создания Elias-Fano. Возвращаем результат, чтобы JIT не удалил код.

```java
    @Benchmark
    public NaiveSortedLongs buildNaive() {
        long[] arr = new long[size];
        for (int i = 0; i < size; i++) {
            arr[i] = sequence.get(i);
        }
        return new NaiveSortedLongs(arr);
    }
```
**Строки 92-99**: Измерение времени создания naive структуры (включая копирование).

#### Бенчмарки доступа

```java
    @Benchmark
    public long randomAccessEliasFano() {
        long sum = 0;
        for (int idx : randomIndices) {
            sum += ef.get(idx);
        }
        return sum;
    }
```
**Строки 102-109**: 1000 случайных обращений к Elias-Fano. Суммируем для предотвращения оптимизаций.

```java
    @Benchmark
    public long randomAccessNaive() {
        long sum = 0;
        for (int idx : randomIndices) {
            sum += naive.get(idx);
        }
        return sum;
    }
```
**Строки 111-118**: 1000 случайных обращений к массиву.

```java
    @Benchmark
    public long sequentialAccessEliasFano() {
        long sum = 0;
        int n = ef.size();
        for (int i = 0; i < n; i++) {
            sum += ef.get(i);
        }
        return sum;
    }
```
**Строки 120-128**: Последовательный обход всех элементов Elias-Fano.

```java
    @Benchmark
    public long sequentialAccessNaive() {
        long sum = 0;
        int n = naiveArray.length;
        for (int i = 0; i < n; i++) {
            sum += naive.get(i);
        }
        return sum;
    }
```
**Строки 130-138**: Последовательный обход массива.

#### Бенчмарки поиска

```java
    @Benchmark
    public int countLessThanEliasFano() {
        int count = 0;
        for (long val : randomValues) {
            count += ef.countLessThan(val);
        }
        return count;
    }
```
**Строки 141-148**: 1000 бинарных поисков в Elias-Fano.

```java
    @Benchmark
    public int countLessThanNaive() {
        int count = 0;
        for (long val : randomValues) {
            count += naive.countLessThan(val);
        }
        return count;
    }
```
**Строки 150-157**: 1000 бинарных поисков в массиве.

#### Метод main

```java
    public static void main(String[] args) throws RunnerException {
        Options opt = new OptionsBuilder()
                .include(EliasFanoBenchmark.class.getSimpleName())
                .build();
```
**Строки 160-163**: Создание конфигурации JMH. `include` указывает какие бенчмарки запускать.

```java
        Collection<RunResult> results = new Runner(opt).run();
```
**Строка 165**: Запуск всех бенчмарков. Результаты сохраняются в коллекцию.

```java
        String header = String.format("%-35s %12s %10s %15s %s",
                "Benchmark", "Size", "Density", "Score", "Units");
        
        StringBuilder sb = new StringBuilder();
        sb.append(header).append("\n");
```
**Строки 168-172**: Формирование заголовка таблицы результатов.

```java
        for (RunResult result : results) {
            String benchmark = result.getPrimaryResult().getLabel()
                    .replace("org.example.benchmark.EliasFanoBenchmark.", "");
            double score = result.getPrimaryResult().getScore();
            String unit = result.getPrimaryResult().getScoreUnit();
            String density = result.getParams().getParam("density");
            String size = result.getParams().getParam("size");
            
            String line = String.format("%-35s %12s %10s %15.3f %s",
                    benchmark, size, density, score, unit);
            sb.append(line).append("\n");
        }
```
**Строки 174-185**: Форматирование каждого результата:
- Убираем длинный префикс из имени бенчмарка
- Извлекаем параметры и результат
- Форматируем в строку таблицы

```java
        System.out.println("\n" + sb);
```
**Строка 188**: Вывод в консоль.

```java
        try (PrintWriter writer = new PrintWriter(new FileWriter("benchmark-results.txt"))) {
            writer.print(sb);
        } catch (IOException e) {
            System.err.println("Failed to write results: " + e.getMessage());
        }
    }
}
```
**Строки 191-196**: Сохранение в файл с обработкой ошибок.

---

## 4. Алгоритмы и структуры данных

### 4.1 Структура EliasFanoCompact

```
┌─────────────────────────────────────────────────────────────────────┐
│                        EliasFanoCompact                              │
├─────────────────────────────────────────────────────────────────────┤
│  Метаданные:                                                        │
│    n = 5 (количество элементов)                                     │
│    max = 15 (максимальное значение)                                 │
│    L = 1 (бит на нижнюю часть)                                      │
│    lowerMask = 0b1 = 1                                              │
│    K = 512 (размер блока checkpoint'ов)                             │
├─────────────────────────────────────────────────────────────────────┤
│  lowerPacked: long[]                                                │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ bit0 │ bit1 │ bit2 │ bit3 │ bit4 │ ... (пустые биты) ...    │  │
│  │  1   │  1   │  0   │  0   │  1   │                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  (всего n × L = 5 × 1 = 5 бит, упаковано в 1 long)                 │
├─────────────────────────────────────────────────────────────────────┤
│  upper: BitSet                                                      │
│  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                │
│  │ 0 │ 1 │ 0 │ 1 │ 0 │ 0 │ 1 │ 0 │ 0 │ 1 │ 0 │ 1 │                │
│  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                │
│    0   1   2   3   4   5   6   7   8   9  10  11                   │
│  (позиция i-й единицы = hi[i] + i)                                  │
├─────────────────────────────────────────────────────────────────────┤
│  oneCheckpointPos: int[]                                            │
│  ┌─────────┐                                                        │
│  │ pos[0]=1│  (позиция 0-й единицы)                                │
│  └─────────┘                                                        │
│  (только 1 элемент, т.к. n < K)                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Пошаговый пример кодирования

**Входные данные**: последовательность [3, 5, 8, 12, 15]

**Шаг 1: Вычисление параметров**
```
n = 5
max = 15
u = max + 1 = 16
div = u / n = 16 / 5 = 3
L = floor(log₂(3)) = 1
lowerMask = (1 << 1) - 1 = 1 = 0b1
```

**Шаг 2: Разбиение чисел**
```
value   binary    hi (v >> 1)   lo (v & 1)
  3     0011          1             1
  5     0101          2             1
  8     1000          4             0
 12     1100          6             0
 15     1111          7             1
```

**Шаг 3: Запись нижних бит**
```
lowerPacked[0] = 0b10011 = 19
                   ↑↑↑↑↑
                   43210 (индексы бит)
                   
Биты: [1, 1, 0, 0, 1] для элементов [0, 1, 2, 3, 4]
```

**Шаг 4: Запись верхних бит**
```
i=0: pos = hi + i = 1 + 0 = 1  → upper.set(1)
i=1: pos = hi + i = 2 + 1 = 3  → upper.set(3)
i=2: pos = hi + i = 4 + 2 = 6  → upper.set(6)
i=3: pos = hi + i = 6 + 3 = 9  → upper.set(9)
i=4: pos = hi + i = 7 + 4 = 11 → upper.set(11)

Результат: 0 1 0 1 0 0 1 0 0 1 0 1
           0 1 2 3 4 5 6 7 8 9 10 11
```

**Шаг 5: Создание checkpoint'ов**
```
oneCheckpointPos[0] = 1 (позиция 0-й единицы)
(т.к. n=5 < K=512, только один checkpoint)
```

### 4.3 Пошаговый пример декодирования

**Задача**: получить элемент с индексом 2 (должно быть 8)

**Шаг 1: select1(2)**
```
block = 2 / 512 = 0
offset = 2 % 512 = 2
pos = oneCheckpointPos[0] = 1

Ищем 2 единицы после позиции 1:
  t=0: pos = nextSetBit(2) = 3
  t=1: pos = nextSetBit(4) = 6

Результат: select1(2) = 6
```

**Шаг 2: Восстановление hi**
```
hi = pos - i = 6 - 2 = 4
```

**Шаг 3: readLower(2)**
```
bitPos = 2 * 1 = 2
word = 2 / 64 = 0
shift = 2 % 64 = 2

v = lowerPacked[0] >>> 2 = 0b10011 >>> 2 = 0b100 = 4
lo = v & lowerMask = 4 & 1 = 0
```

**Шаг 4: Сборка значения**
```
value = (hi << L) | lo = (4 << 1) | 0 = 8 ✓
```

### 4.4 Пошаговый пример бинарного поиска

**Задача**: countLessThan(10) для [3, 5, 8, 12, 15]

```
Начало: lo=0, hi=5

Итерация 1:
  mid = (0 + 5) / 2 = 2
  get(2) = 8
  8 < 10 → lo = 3

Итерация 2:
  mid = (3 + 5) / 2 = 4
  get(4) = 15
  15 >= 10 → hi = 4

Итерация 3:
  mid = (3 + 4) / 2 = 3
  get(3) = 12
  12 >= 10 → hi = 3

Итерация 4:
  lo = 3, hi = 3 → выход из цикла

Результат: 3 (элементы 3, 5, 8 меньше 10)
```

### 4.5 Сравнение сложности операций

| Операция | Elias-Fano | Naive (long[]) |
|----------|------------|----------------|
| Построение | O(n) | O(n) |
| get(i) | O(K) | O(1) |
| countLessThan(x) | O(K × log n) | O(log n) |
| Память | O(n) бит ≈ 2n | O(n × 64) бит |
| Итерация | O(n × K) | O(n) |

---

## 5. Примеры использования

### 5.1 Базовое использование

```java
import org.example.EliasFanoCompact;
import java.util.List;
import java.util.Arrays;

public class Example {
    public static void main(String[] args) {
        // Создание из списка
        List<Long> data = Arrays.asList(3L, 5L, 8L, 12L, 15L);
        EliasFanoCompact ef = new EliasFanoCompact(data);
        
        // Доступ по индексу
        long value = ef.get(2);  // 8
        
        // Поиск
        int count = ef.countLessThan(10L);  // 3
        
        // Статистика
        System.out.println("Элементов: " + ef.size());
        System.out.println("Максимум: " + ef.max());
        System.out.println("Бит на элемент: " + ef.lowerBitsCount());
        System.out.println("Размер (байт): " + ef.approxBytes());
    }
}
```

### 5.2 Итерация по всем элементам

```java
EliasFanoCompact ef = new EliasFanoCompact(data);

// Стандартный цикл
for (int i = 0; i < ef.size(); i++) {
    long value = ef.get(i);
    // обработка value
}

// Или через Stream (создаём свой)
long sum = java.util.stream.IntStream.range(0, ef.size())
    .mapToLong(ef::get)
    .sum();
```

### 5.3 Выбор между Elias-Fano и массивом

```java
public interface SortedLongSequence {
    long get(int i);
    int size();
    int countLessThan(long x);
}

public static SortedLongSequence create(List<Long> data, boolean optimizeMemory) {
    if (optimizeMemory) {
        return new EliasFanoWrapper(new EliasFanoCompact(data));
    } else {
        long[] arr = data.stream().mapToLong(Long::longValue).toArray();
        return new NaiveWrapper(new NaiveSortedLongs(arr));
    }
}
```

**Когда использовать Elias-Fano**:
- Миллионы элементов
- Память ограничена
- Доступ нечастый или последовательный
- Данные читаются с диска

**Когда использовать массив**:
- Частый случайный доступ
- Память не ограничена
- Критична максимальная скорость

---

## 6. Результаты бенчмарков

### 6.1 Интерпретация результатов

Формат вывода:
```
Benchmark                            Size    Density           Score Units
buildEliasFano                      10000      dense         123.456 us/op
```

- **Benchmark** — имя теста
- **Size** — количество элементов
- **Density** — плотность данных (dense/sparse)
- **Score** — среднее время выполнения
- **Units** — единицы (us/op = микросекунды на операцию)

### 6.2 Ожидаемые соотношения

| Операция | Ожидаемое соотношение EF/Naive |
|----------|--------------------------------|
| build | 2-5× медленнее |
| randomAccess | 10-100× медленнее |
| sequentialAccess | 50-200× медленнее |
| countLessThan | 5-20× медленнее |

### 6.3 Влияние плотности

| Параметр | Dense | Sparse |
|----------|-------|--------|
| L (бит на элемент) | 0-1 | 8-10 |
| Память EF | минимальная | умеренная |
| Сжатие vs naive | 30-50× | 5-10× |

### 6.4 Когда Elias-Fano выигрывает

1. **Большие данные не в RAM**: когда данные не помещаются в память, компактность важнее скорости доступа

2. **Cache-bound системы**: меньший размер → лучше cache hit rate

3. **Distributed системы**: меньше данных передавать по сети

4. **Персистентное хранение**: меньше места на диске, быстрее чтение

### 6.5 Рекомендации

| Сценарий | Рекомендация |
|----------|--------------|
| < 100K элементов | Используйте массив |
| 100K - 10M элементов | Зависит от частоты доступа |
| > 10M элементов | Рассмотрите Elias-Fano |
| Критична latency | Используйте массив |
| Критична память | Используйте Elias-Fano |

---

## Литература

1. **Elias, P. (1974)**. "Efficient Storage and Retrieval by Content and Address of Static Files". *Journal of the ACM*.

2. **Fano, R. (1971)**. "On the Number of Bits Required to Implement an Associative Memory". *MIT Project MAC Report*.

3. **Vigna, S. (2013)**. "Quasi-Succinct Indices". *WSDM '13*.

4. **Ottaviano, G. & Venturini, R. (2014)**. "Partitioned Elias-Fano Indexes". *SIGIR '14*.
