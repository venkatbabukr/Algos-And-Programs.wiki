# New Features of Java
### Functional Programming
* Lambda functions
* Functional interfaces
* References to functions
* Default functions in Interface
### Streams
* IntRange, LongRange etc...
### API Enhancements
* Collection APIs
  * Introduction of streams into collections
  * Array parallel sort etc...
* Date & Time APIs
  * The entire java.time package
* File APIs improvements
  * Files.stream etc...
* Concurrency API improvements
### NashHorn Javascript Engine
### Other additions
* forEach loop
* java.util.Optional
* Type annotations and repeating annotations
# Functional Programming
1. What are the different types of functional references?<br>
   Ans: Four types of function references
   * Reference by type - String::isEmpty, CompletableFuture::join
   * Reference to function in object - System.out::println
   * Reference to static functions - Math::abs
   * Constructor references - HashMap::new
# Java 8 new packages & classes to gloss over
1. java.util.stream
   * Collectors: counting(), reducing(), joining(), joining(CharSequence), toCollection(), toList(), toSet(), partitionBy(), toMap()
   * Stream
     * peek
     * filter, findFirst, findAny
     * allMatch, anyMatch
     * map, flatMap
     * count, reduce, forEach
     * collect, toArray
     * parallel, sequential, sorted
   * IntStream: of(Int), of(Int...), range(begin, end), rangeClosed(begin, end)
   * LongStream: -do-
   * DoubleStream: -do-
2. java.util.function
   * Function, BiFunction
   * Consumer, BiConsumer
   * Supplier, IntSupplier
   * Predicate, BiPredicate, IntPredicate