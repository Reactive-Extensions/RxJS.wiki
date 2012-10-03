# Observable object #

The Observable object represents a push based collection.

The Observer and Objects interfaces provide a generalized mechanism for push-based notification, also known as the observer design pattern. The Observable object represents the object that sends notifications (the provider); the Observer object represents the class that receives them (the observer). 

## Methods ##

The Observable object has the following methods:

- [aggregate](#aggregate)
- [all](#all)

## <a id="aggregate"></a>aggregate ##

Applies an accumulator function over an observable sequence, returning the result of the aggregation as a single element in the result sequence. The specified seed value is used as the initial accumulator value.  

For aggregation behavior with incremental intermediate results, see scan method.

    aggregate: ([seed], accumulator)

### Parameters ###

seed
: _Optional_ - The initial accumulator value.

accumulator
: _Required_ - An accumulator function to be invoked on each element.

### Return value ###

An observable sequence containing a single element with the final accumulator value.

### Examples ###

The following example illustrates the aggregate function called without a seed.

    /* Without seed */
    var obs = Rx.Observable
        .range(0, 10)
		.aggregate( function (acc, x) { 
        	return acc + x;
    	});

The following example provides a seed of 10 as the initial accumulate.

    /* With seed */
    var obs = Rx.Observable
        .range(0, 10)
		.aggregate(10, function (acc, x) { 
        	return acc + x;
    	});

### Dependencies ###

Browser:

- rx.js
- rx.aggregates.js

NPM:

- rx module

NuGet:

- RxJS-Aggregates

## <a id="all"></a>all ##

