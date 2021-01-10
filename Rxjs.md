## **RXJS**

RxJS is a library for composing asynchronous and event-based programs by using observable sequences. It provides one core type, the Observable, satellite types (Observer, Schedulers, Subjects) and operators inspired by Array#extras (map, filter, reduce, every, etc) to allow handling asynchronous events as collections.

ReactiveX combines the Observer pattern with the Iterator pattern and functional programming with collections to fill the need for an ideal way of managing sequences of events.

### **The building blocks of RxJS:**

- __Observable__: represents the idea of an invokable collection of future values or events.
- __Observer__: is a collection of callbacks that knows how to listen to values delivered by the Observable.
- __Subscription__: represents the execution of an Observable, is primarily useful for cancelling the execution.
- __Operators__: are pure functions that enable a functional programming style of dealing with collections with operations like map, filter, concat, reduce, etc.
- __Subject__: is the equivalent to an EventEmitter, and the only way of multicasting a value or event to multiple Observers.
- __Schedulers__: are centralized dispatchers to control concurrency, allowing us to coordinate when computation happens on e.g. setTimeout or requestAnimationFrame or others.

#### **First examples:**
Normally you register event listeners.
```javascript
document.addEventListener('click', () => console.log('Clicked!'));
```

Using RxJS you create an observable instead.
```javascript
import { fromEvent } from 'rxjs';

fromEvent(document, 'click').subscribe(() => console.log('Clicked!'));
```

#### Purity
What makes RxJS powerful is its ability to produce values using pure functions. That means your code is less prone to errors.
Normally you would create an impure function, where other pieces of your code can mess up your state.

```javascript
let count = 0;
document.addEventListener('click', () => console.log(`Clicked ${++count} times`));
```

Using RxJS you isolate the state.

```javascript
import { fromEvent } from 'rxjs';
import { scan } from 'rxjs/operators';

fromEvent(document, 'click')
  .pipe(scan(count => count + 1, 0))
  .subscribe(count => console.log(`Clicked ${count} times`));
```

The scan operator works just like reduce for arrays. It takes a value which is exposed to a callback. The returned value of the callback will then become the next value exposed the next time the callback runs.

#### Flow

RxJS has a whole range of operators that helps you control how the events flow through your observables.
This is how you would allow at most one click per second, with plain JavaScript:

```javascript
let count = 0;
let rate = 1000;
let lastClick = Date.now() - rate;
document.addEventListener('click', () => {
  if (Date.now() - lastClick >= rate) {
    console.log(`Clicked ${++count} times`);
    lastClick = Date.now();
  }
});
```

With RxJS:

```javascript
import { fromEvent } from 'rxjs';
import { throttleTime, scan } from 'rxjs/operators';

fromEvent(document, 'click')
  .pipe(
    throttleTime(1000),
    scan(count => count + 1, 0)
  )
  .subscribe(count => console.log(`Clicked ${count} times`));
```

Other flow control operators are filter, delay, debounceTime, take, takeUntil, distinct, distinctUntilChanged etc.

according to the oficial rxjs documentation, You can think of RxJS as __Lodash__ for events.

Learn more about RxJs here: https://rxjs-dev.firebaseapp.com/

***
[Next: Unit testing Introduction](/rimander123/react-js-training-course/wiki/Unittest-Introduction)