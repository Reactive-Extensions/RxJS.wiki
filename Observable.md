# Observable object #

The Observable object represents a push based collection.

The Observer and Objects interfaces provide a generalized mechanism for push-based notification, also known as the observer design pattern. The Observable object represents the object that sends notifications (the provider); the Observer object represents the class that receives them (the observer). 

## Methods ##

Observable methods:

- [amb](#amb1)
- [catchException](#catchException1)
- [concat](#concat1)
- [create](#create)
- [createWithDisposable](#createWithDisposable)
- [defer](#defer)
- [forIn](#forIn)
- [forkJoin](#forkJoin1)
- [fromArray](#fromArray)
- [generate](#generate)
- [generateWithAbsoluteTime](#generateWithAbsoluteTime)
- [generateWithRelativeTime](#generateWithRelativeTime)
- [ifThen](#ifThen)
- [interval](#interval)
- [merge](#merge1)
- [never](#never)
- [onErrorResumeNext](#onErrorResumeNext1)
- [range](#range)
- [repeat](#repeat1)
- [returnValue](#returnValue)
- [start](#start)
- [switchCase](#switchCase)
- [timer](#timer)
- [toAsync](#toAsync)
- [when](#when)
- [whileDo](#whileDo)

Observable instance methods:

- [aggregate](#aggregate)
- [all](#all)
- [amb](#amb2)
- [and](#and)
- [asObservable](#asObservable)
- [average](#average)
- [buffer](#buffer)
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
- [doWhile](#doWhile)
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
- [skipWhile](#skipWhile)
- [startWith](#startWith)
- [subscribe](#subscribe)
- [subscribeOn](#subscribeOn)
- [sum](#sum)
- [switchLatest](#switchLatest)
- [take](#take)
- [takeLast](#takeLast)
- [takeUntil](#takeUntil)
- [takeWhile](#takeWhile)
- [throwException](#throwException)
- [timeInterval](#timeInterval)
- [timeout](#timeout)
- [toArray](#toArray)
- [using](#using)
- [where](#where)
- [window](#window)
- [windowWithCount](#windowWithCount)
- [windowWithTime](#windowWithTime)
- [windowWithTimeOrCount](#windowWithTimeOrCount)
- [zip](#zip)

## _Observable Methods_ ##

## <a id="amb1"></a>amb

## <a id="catchException1"></a>catchException

## <a id="concat1"></a>concat

## <a id="create"></a>create

Creates an observable sequence from a specified subscribe method implementation.

	Rx.Observable.create(subscribe)

### Parameters ###

* subscribe
> _Required_ **Function** - Implementation of the resulting observable sequence's subscribe method, returning a function that will be wrapped in an Disposable.

### Example ###

The following example illustrates wrapping an event by using the create method.

```js

function fromEvent (element, eventName) {
	return Rx.Observable.create( function (observer) {
	
		// Create handler function to handle onNext calls
		function handler (e) {
			observer.onNext(e);
		}

		element.addEventListener(eventName, handler, false);

		// The disposable function removes the handler
		return function () {
			element.removeEventListener(eventName, handler, false);
		};
	});
}

fromEvent(document, 'mousemove')
	.subscribe(function (e) {
		/* Handle mouse movements */
	});

```

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="createWithDisposable"></a>createWithDisposable

Creates an observable sequence from a specified Subscribe method implementation.

	Rx.Observable.createWithDisposable(subscribe)

### Parameters ###

* subscribe
> _Required_ **Function** - Implementation of the resulting observable sequence's subscribe method.

### Return Value ###

The observable sequence with the specified implementation for the subscribe method.

### Example ###

The following example illustrates the createWithDisposable method by creating another observable sequence from an interval of every 500 milliseconds.  After five iterations of yielding a value by observer.onNext, the sequence is ended by calling observer.onCompleted().

```js

var obs1 = Rx.Observable.interval(500 /* ms */);

var obs2 = Rx.Observable.createWithDisposable( function (observer) {

	var count = 0;

	return obs1.subscribe( function (i) {
		observer.onNext(count);

		if (++count === 5) {
			observer.onCompleted();
		}
	});
});
```

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="defer"></a>defer

Returns an observable sequence that invokes the specified factory function whenever a new observer subscribes.

	Rx.Observable.defer(observableFactory)

### Parameters ###

* observableFactory
> _Required_ **Function** - Observable factory function to invoke for each observer that subscribes to the resulting sequence.

### Return Value ###

An observable sequence whose observers trigger an invocation of the given observable factory function.

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="forIn"></a>forIn
## <a id="forkJoin1"></a>forkJoin1
## <a id="fromArray"></a>fromArray
## <a id="generate"></a>generate
## <a id="generateWithAbsoluteTime"></a>generateWithAbsoluteTime
## <a id="generateWithRelativeTime"></a>generateWithRelativeTime
## <a id="ifThen"></a>ifThen
## <a id="interval"></a>interval
## <a id="merge1"></a>merge
## <a id="never"></a>never
## <a id="onErrorResumeNext1"></a>onErrorResumeNext
## <a id="range"></a>range
## <a id="repeat1"></a>repeat
## <a id="returnValue"></a>returnValue
## <a id="start"></a>start
## <a id="switchCase"></a>switchCase
## <a id="timer"></a>timer
## <a id="toAsync"></a>toAsync
## <a id="when"></a>when
## <a id="whileDo"></a>whileDo

## _Observable Instance Methods_ ##

## <a id="aggregate"></a>aggregate ##

Applies an accumulator function over an observable sequence, returning the result of the aggregation as a single element in the result sequence. The specified seed value is used as the initial accumulator value.  

For aggregation behavior with incremental intermediate results, see scan method.

```js
obs.aggregate([seed], accumulator)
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
```js
/* With seed */
var obs = Rx.Observable
    .range(0, 10)
    .aggregate(10, function (acc, x) { 
        return acc + x;
    });
```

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

    obs.all(predicate)

### Parameters ###

* predicate
> _Required_ **Function** - A function to test each element for a condition.

### Return Value ###

An observable sequence containing a single element determining whether all elements in the source sequence pass the test in the specified predicate.

### Example ###

The following example tests whether all items are greater than 3.

```js
var observable = Rx.Observable
	.fromArray([4, 6, 8])
	.all( function (x) {
		return x > 3;
	});
```

### Dependencies ###

Files:

- rx.js
- rx.aggregates.js

NPM:

- rx module

NuGet:

- RxJS-Aggregates

## <a id="amb2"></a>amb

Propagates the observable sequence that reacts first.

	obs.amb(second)

### Parameters ###

* second
> _Required_ **Observable** - Second observable sequence.

### Return Value ###

An observable sequence that surfaces either of the given sequences, whichever reacted first.

### Example ###

The following example illustrates the amb method which selects the obs2 as the sequence which will react first.

```js
var obs1 = Rx.Observable.timer(500);
var obs2 = Rx.Observable.timer(300);
var obs3 = obs1.amb(obs2);
```
### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="and"></a>and
## <a id="asObservable"></a>asObservable
## <a id="average"></a>average
## <a id="buffer"></a>buffer
## <a id="bufferWithCount"></a>bufferWithCount
## <a id="bufferWithTimeOrCount"></a>bufferWithTimeOrCount
## <a id="catchException2"></a>catchException

Continues an observable sequence that is terminated by an exception with the next observable sequence or handler which returns an observable sequence.

	obs.catchException(handler)
	obs.catchException(second)

### Parameters ###

* handler
> _Required_ *Function* - Exception handler function that returns an observable sequence given the error that occurred in the first sequence

* second
> _Required_ *Observable* - A second observable sequence used to produce results when an error occurred in the first sequence.

### Return Value ###

An observable sequence containing the first sequence's elements, followed by the elements of the handler sequence in case an exception occurred.

### Example ###

The following example illustrates the catchException method with a handler function.

```js
var error = new Error('Exception');
var obs1 = Rx.Observable.throwException(error);
var obs2 = obs1
	.catchException( function (e) {
		return Rx.Observable.returnValue('Error: ' + e);
	});
```

The next example illustrates the catchException method with a second observable.

```js
var error = new Error('Exception');
var obs1 = Rx.Observable.throwException(error);
var obs2 = Rx.Observable.returnValue(42);

var obs3 = obs1.catchException(obs2);
```

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="combineLatest"></a>combineLatest
## <a id="concat2"></a>concat

Concatenates the second observable sequence to the first observable sequence upon successful termination of the first.

	obs.concat(second)

### Parameters ###

* second
> _Required_ *Observable* - Second observable sequence.

### Return Value ###

An observable sequence that contains the elements of the first sequence, followed by those of the second the sequence.

### Example ###

The following example illustrates using the concat method to concatenate the second observable to the first.

```js
var obs1 = Rx.Observable.returnValue(1);
var obs2 = Rx.Observable.returnValue(2);

var obs3 = obs1.concat(obs2);

obs3.subscribe( function (x) {
	console.log(x);
});
```

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="contains"></a>contains
## <a id="count"></a>count
## <a id="defaultIfEmpty"></a>defaultIfEmpty
## <a id="delay"></a>delay
## <a id="dematerialize"></a>dematerialize
## <a id="distinct"></a>distinct
## <a id="whildistinctUntilChangedeDo"></a>distinctUntilChanged
## <a id="doAction"></a>doAction

## <a id="doWhile"></a>doWhile

Repeats the given Observable as long as the specified condition holds, where the condition is evaluated after each repeated Observable completed.

	obs.doWhile(condition)

### Parameters ###

* condition
> _Required_ **Function** - Condition that will be evaluated upon the completion of an iteration through the <paramref name="source"/>, to determine whether repetition of the source is required.

### Return Value ###

The observable sequence obtained by concatenating the observable sequence as long as the condition holds.

### Example ###

### Return Value ###

An observable sequence whose observers trigger an invocation of the given observable factory function.

### Dependencies ###

Files:

- rx.js

NPM:

- rx module

NuGet:

- RxJS-Main

## <a id="elementAt"></a>elementAt
## <a id="elementAtOrDefault"></a>elementAtOrDefault
## <a id="empty"></a>empty
## <a id="expand"></a>expand
## <a id="finallyAction"></a>finallyAction
## <a id="first"></a>first
## <a id="firstOrDefault"></a>firstOrDefault
## <a id="forkJoin2"></a>forkJoin
## <a id="groupBy"></a>groupBy
## <a id="groupByUntil"></a>groupByUntil
## <a id="groupJoin"></a>groupJoin
## <a id="ignoreElements"></a>ignoreElements
## <a id="join"></a>join
## <a id="last"></a>last
## <a id="lastOrDefault"></a>lastOrDefault
## <a id="max"></a>max
## <a id="maxBy"></a>maxBy
## <a id="merge2"></a>merge
## <a id="mergeObservable"></a>mergeObservable
## <a id="min"></a>min
## <a id="minBy"></a>minBy
## <a id="multicast"></a>multicast
## <a id="observeOn"></a>observeOn
## <a id="onErrorResumeNext2"></a>onErrorResumeNext
## <a id="publish"></a>publish
## <a id="publishLast"></a>publishLast
## <a id="publishValue"></a>publishValue
## <a id="refCount"></a>refCount
## <a id="repeat2"></a>repeat
## <a id="replay"></a>replay
## <a id="retry"></a>retry
## <a id="sample"></a>sample
## <a id="scan"></a>scan
## <a id="select"></a>select
## <a id="selectMany"></a>selectMany
## <a id="single"></a>single
## <a id="singleOrDefault"></a>singleOrDefault
## <a id="single"></a>single
## <a id="singleOrDefault"></a>singleOrDefault
## <a id="skipUntil"></a>skipUntil
## <a id="skipWhile"></a>skipWhile
## <a id="startWith"></a>startWith
## <a id="subscribe"></a>subscribe
## <a id="subscribeOn"></a>subscribeOn
## <a id="sum"></a>sum
## <a id="switchLatest"></a>switchLatest
## <a id="take"></a>take
## <a id="takeLast"></a>takeLast
## <a id="takeUntil"></a>takeUntil
## <a id="takeWhile"></a>takeWhile
## <a id="throwException"></a>throwException
## <a id="timeInterval"></a>timeInterval
## <a id="timeout"></a>timeout
## <a id="toArray"></a>toArray
## <a id="using"></a>using
## <a id="where"></a>where
## <a id="window"></a>window
## <a id="windowWithCount"></a>windowWithCount
## <a id="windowWithTime"></a>windowWithTime
## <a id="windowWithTimeOrCount"></a>windowWithTimeOrCount
## <a id="zip"></a>zip
