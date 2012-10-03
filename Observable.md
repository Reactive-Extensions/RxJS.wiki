# Observable object #

The Observable object represents a push based collection.

The Observer and Objects interfaces provide a generalized mechanism for push-based notification, also known as the observer design pattern. The Observable object represents the object that sends notifications (the provider); the Observer object represents the class that receives them (the observer). 

## Methods ##

Observable methods:

- [catchException](#catchException1)
- [concat](#concat1)
- [create](#create)
- [createWithDisposable](#createWithDisposable)
- [defer](#defer)
- [doWhile](#doWhile)
- [forIn](#forIn)
- [forkJoin](#forkJoin1)
- [fromArray](#fromArray)
- [generate](#generate)
- [generateWithAbsoluteTime](#generateWithAbsoluteTime)
- [generateWithRelativeTime](#generateWithRelativeTime)
- [ifThen](#ifThen)
- [merge](#merge1)
- [never](#never)
- [onErrorResumeNext](#onErrorResumeNext1)
- [range](#range)
- [repeat](#repeat1)
- [returnValue](#returnValue)
- [switchCase](#switchCase)
- [whileDo](#whileDo)

Observable instance methods:

- [aggregate](#aggregate)
- [all](#all)
- [amb](#amb)
- [and](#and)
- [asObservable](#asObservable)
- [average](#average)
- [bufferWithCount](#bufferWithCount)
- [bufferWithTime](#bufferWithTime)
- [bufferWithTimeOrCount](#bufferWithTimeOrCount)
- [catchException](#catchException2)
- [combineLatest](#combineLatest)
- [concat](#concat2)
- [contains](#contains)
- [count](#count)
- [defaultIfEmpty](#defaultIfEmpty)
- [delay](#delay)
- [dematerialize](#dematerialize)
- [distinct](#distinct)
- [distinctUntilChanged](#distinctUntilChanged)
- [doAction](#doAction)
- [elementAt](#elementAt)
- [elementAtOrDefault](#elementAtOrDefault)
- [empty](#empty)
- [expand](#expand)
- [finallyAction](#finallyAction)
- [first](#first)
- [firstOrDefault](#firstOrDefault)
- [forkJoin](#forkJoin2)
- [groupBy](#groupBy)
- [groupByUntil](#groupByUntil)
- [groupJoin](#groupJoin)
- [ignoreElements](#ignoreElements)
- [interval](#interval)
- [join](#join)
- [last](#first)
- [lastOrDefault](#lastOrDefault)
- [max](#max)
- [maxBy](#maxBy)
- [merge](#merge2)
- [mergeObservable](#mergeObservable)
- [min](#min)
- [minBy](#minBy)
- [multicast](#multicast)
- [observeOn](#observeOn)
- [onErrorResumeNext](#onErrorResumeNext2)
- [publish](#publish)
- [publishLast](#publishLast)
- [publishValue](#publishValue)
- [refCount](#refCount)
- [repeat](#repeat2)
- [replay](#replay)
- [retry](#retry)
- [sample](#sample)
- [scan](#scan)
- [select](#select)
- [selectMany](#selectMany)
- [single](#single)
- [singleOrDefault](#singleOrDefault)
- [skip](#single)
- [skipLast](#singleOrDefault)
- [skipUntil](#skipUntil)

## <a id="aggregate"></a>aggregate ##

Applies an accumulator function over an observable sequence, returning the result of the aggregation as a single element in the result sequence. The specified seed value is used as the initial accumulator value.  

For aggregation behavior with incremental intermediate results, see scan method.

```js
aggregate: ([seed], accumulator) -> Observable
```

### Parameters ###

*  seed
> _Optional_ **Object** - The initial accumulator value.

* accumulator
> _Required_ **Function** - An accumulator function to be invoked on each element.

### Return value ###

An observable sequence containing a single element with the final accumulator value.

### Example ###

The following example illustrates the aggregate function called without a seed.
```js
/* Without seed */
var obs = Rx.Observable
    .range(0, 10)
    .aggregate( function (acc, x) { 
        return acc + x;
});
```

The following example provides a seed of 10 as the initial accumulate.

    /* With seed */
    var obs = Rx.Observable
        .range(0, 10)
		.aggregate(10, function (acc, x) { 
        	return acc + x;
    	});

### Dependencies ###

Files:

- rx.js
- rx.aggregates.js

NPM:

- rx module

NuGet:

- RxJS-Aggregates

## <a id="all"></a>all ##

Determines whether all elements of an observable sequence satisfy a condition.

    all: (predicate) -> Observable

### Parameters ###

* predicate
> _Required_ **Function** - A function to test each element for a condition.

### Return Value ###

An observable sequence containing a single element determining whether all elements in the source sequence pass the test in the specified predicate.

### Example ###

The following example tests whether all items are greater than 3.

    var observable = Rx.Observable
		.fromArray([4, 6, 8])
		.all( function (x) {
			return x > 3;
		});

### Dependencies ###

Files:

- rx.js
- rx.aggregates.js

NPM:

- rx module

NuGet:

- RxJS-Aggregates

