## matcher(マッチャー)

#### 単純な値
```javascript
test('two plus two is four', () => {
  expect(2 + 2).toBe(4); // OK
});
```

```javascript
test('string check', () => {
  expect('hoge').toBe('hoge'); // OK
});
```

#### オブジェクトや配列
`toEqual`は、オブジェクトまたは配列の全フィールドを再帰的にチェックする。  
  
オブジェクトの比較  
```javascript
test('object assignment', () => {
  const data = {one: 1};
  data['two'] = 2;
  expect(data).toEqual({one: 1, two: 2}); // OK
});

test('object assignment', () => {
  const data = {one: 1};
  data['two'] = 2;
  // two, one の順序を入れ替えた
  expect(data).toEqual({two: 2, one: 1}); // OK
});
```

配列の比較  
```javascript
test('array check', () => {
  const data = [1, 2, 3];
  expect(data).toEqual([1, 2, 3]); // OK
});

test('array check', () => {
  const data = [1, 2, 3];
  expect(data).toEqual([1, 2, 4]); // NG
});
```

#### 反対のテスト
```javascript
test('not zero', () => {
  expect(1 + 2).not.toBe(0); // OK
});
```

#### 真偽値
- `toBeNull`は`null`のみ一致する
- `toBeUndefined `は`undefined`のみ一致する
- `toBeDefined`は`toBeUndefined`と反対になる
- `toBeTruthy`は`ifステートメント`で真であるとみなすものに一致する
- `toBeFalsy`は`ifステートメント`で偽であるとみなすものに一致する

```javascript
test('null', () => {
  const n = null;
  // all OK
  expect(n).toBeNull();
  expect(n).toBeDefined();
  expect(n).not.toBeUndefined();
  expect(n).not.toBeTruthy();
  expect(n).toBeFalsy();
});

test('undefined', () => {
  const n = undefined;
  // all OK
  expect(n).not.toBeNull();
  expect(n).not.toBeDefined();
  expect(n).toBeUndefined();
  expect(n).not.toBeTruthy();
  expect(n).toBeFalsy();
});

test('zero', () => {
  const z = 0;
  // all OK
  expect(z).not.toBeNull();
  expect(z).toBeDefined();
  expect(z).not.toBeUndefined();
  expect(z).not.toBeTruthy();
  expect(z).toBeFalsy();
});
```

#### 数値
```javascript
test('two plus two', () => {
  const value = 2 + 2;
  // all OK
  expect(value).toBeGreaterThan(3);
  expect(value).toBeGreaterThanOrEqual(3.5);
  expect(value).toBeLessThan(5);
  expect(value).toBeLessThanOrEqual(4.5);

  // 数値の場合は、toBe と toEqual は同等である
  expect(value).toBe(4);
  expect(value).toEqual(4);
});
```

浮動小数点の値が同一であるか確認する場合は`toBeCloseTo`を使う。  
→丸め込み誤差が原因で期待通り動作しないため

```javascript
test('adding floating point numbers', () => {
  const value = 0.1 + 0.2;
  expect(value).toBe(0.3);        // NG
  expect(value).toBeCloseTo(0.3); // OK
});
```

`toBe`でもOKになる場合はあるが`toBeCloseTo`と使い分けるのは面倒なので常に後者を使う方が良さそう。
```javascript
test('adding floating point numbers', () => {
  const value = 0.5 + 0.25;
  expect(value).toBe(0.75);        // OK
  expect(value).toBeCloseTo(0.75); // OK
});
```

#### 文字列
正規表現を使用できる。
```javascript
test('there is no I in team', () => {
  expect('team').not.toMatch(/I/); // OK
});

test('but there is a "stop" in Christoph', () => {
  expect('Christoph').toMatch(/stop/); // OK
});
```

#### 配列と反復可能なオブジェクト
`toContain`を使用すると、配列や反復可能なオブジェクトに特定のアイテムが含まれていることを確認できる。
```javascript
const shoppingList = [
  'apple',
  'orange',
  'banana',
];

test('toContain check', () => {
  expect(shoppingList).toContain('banana'); // OK
  expect(new Set(shoppingList)).toContain('apple'); // OK
});
```

#### 例外
`toThrow`を使用すると、例外をスローすることを確認できる。
```javascript
function doAction() {
  throw new Error('test error throw function.');
}

test('throw Error check', () => {
  expect(doAction).toThrow(); // OK
  expect(doAction).toThrow(Error); // OK

  // エラーメッセージまたは正規表現指定も可能
  expect(doAction).toThrow('test error'); // OK
  expect(doAction).toThrow('error test'); // NG
  expect(doAction).toThrow('test error throw function.'); // OK
  expect(doAction).toThrow(/throw/); // OK
});
```

#### その他
公式リファレンスを参照のこと(matcherだけでもかなりの数がある)  
https://jestjs.io/docs/ja/expect


## Testing Asynchronous Code

#### テスト用の関数作成
```javascript
// 2000ms後に引数callbackを呼ぶだけの関数
const testCallback = (callback) => {
  setTimeout(() => callback('success'), 2000);
};

// promiseサンプル
// 引数がtrueならばresolve(), falseならばreject()する
const testPromise = isSuccess => {
  return new Promise((resolve, reject) => {
    isSuccess ? resolve('success') : reject('error');
  });
};

module.exports = {
  testCallback: testCallback,
  testPromise: testPromise
}
```

#### コールバック
`fetchData`が完了した時点でテスト終了となり`callback`が呼ばれないため、意図した動作にならない。

```javascript
test('Async callback check', () => {
  function callback(data) {
      expect(data).toBe('success');
  }

  fetchData(callback);
});
```

`done`という1つの引数を利用する。  
Jestは`done`コールバックが呼ばれるまで待ち、呼ばれたらテスト終了となる。  
これで意図したように動作する。
```javascript
const fetchData = require('../async');

test('Async callback check', done => {
  function callback(data) {
    try {
      expect(data).toBe('success'); // OK
      done();
    } catch (error) {
      done(error);
    }
  }

  fetchData(callback);
});
```

#### Promises
テストからpromiseを返すと、Jestはそのpromiseがresolve()されるまで待機する。  
promiseがreject()された場合は、テストは自動的に失敗する。
```javascript
test('Async promise(resolve) check', () => {
  return myAsync.testPromise().then(data => {
    expect(data).toBe('success'); // OK
  });
});
```

promiseがreject()されることを期待するケースでは`.catch`メソッドを使用する。  
想定した数のアサーションが呼ばれたことを確認するため`expect.assertions`を必ず追加すること。
```javascript
test('Async promise(reject) check', () => {
  expect.assertions(1);
  return myAsync.testPromise(false).catch(err => {
    expect(err).toMatch('error'); // OK
  });
});
```

#### `.resolves` / `rejects`
expect文で`.resolves`マッチャを使用することもできる。
```javascript
test('Async promise(resolve) check', () => {
  return expect(myAsync.testPromise(true)).resolves.toBe('success'); // OK
});
```

同様に`.resolves`マッチャを使用することもできる。  
promiseが成功した場合は、テストは自動的に失敗します。
```javascript
test('Async promise(reject) check', () => {
  return expect(myAsync.testPromise(false)).rejects.toMatch('error'); // OK
});
```

#### Async / Await
`async`と`await`をテストで使用できる。  
`test`に渡す前の関数に`async`キーワードを記述すれば良い。
```javascript
// resolve.
test('Async promise(async/await) check', async () => {
  const data = await myAsync.testPromise(true);
  expect(data).toBe('success'); // OK
});

// reject.
test('Async promise(async/await) check', async () => {
  expect.assertions(1);
  try {
    await myAsync.testPromise(false);
  } catch (e) {
    expect(e).toMatch('error'); // OK
  }
});
```

`async`と`await`を`.resolves`または`.reject`と組み合わせることもできる。
```javascript
test('Async promise(async/await) check', async () => {
  await expect(myAsync.testPromise(true)).resolves.toBe('success'); // OK
});

test('Async promise(async/await) check', async () => {
  await expect(myAsync.testPromise(false)).rejects.toMatch('error'); // OK
});
```

## Setup and Teardown

#### テストごとにセットアップ作業を繰り返し実行する
多くのテストで繰り返し行う必要がある処理がある場合は、`beforeEach`と`afterEach`を使用します。
```javascript
// テスト開始前に実行したい処理
beforeEach(() => {
  console.log('call beforeEach');
});

// テスト終了後に実行したい処理
afterEach(() => {
  console.log('call afterEach');
});

test('dummy test 1', () => {
  expect(true).toBeTruthy();
});

test('dummy test 2', () => {
  expect(true).toBeTruthy();
});
```

このテストを実行すると、以下の順に処理が実行される。  
1. beforeEach
1. dummy test 1
1. afterEach
1. beforeEach
1. dummy test 2
1. afterEach

#### ワンタイムセットアップ
セットアップがファイルの先頭で1回だけ実行される。
```javascript
beforeAll(() => {
  console.log('call beforeAll');
})

afterAll(() => {
  console.log('call afterAll');
})

test('dummy test 1', () => {
  expect(true).toBeTruthy();
});

test('dummy test 2', () => {
  expect(true).toBeTruthy();
});
```

このテストを実行すると、以下の順に処理が実行される。  
1. beforeAll
1. dummy test 1
1. dummy test 2
1. afterAll

#### スコープ
`describe`ブロックを使って複数のテストをグループ化することができる。  
`before`と`after`ブロックは`describe`ブロックの中のテストにだけ適用される。

```javascript
// ファイル内のすべてのテストに作用する
beforeEach(() => {
  console.log('beforeEach');
});

test('dummy test 1', () => {
  console.log('test 1');
  expect(true).toBeTruthy();
});

test('dummy test 2', () => {
  console.log('test 2');
  expect(true).toBeTruthy();
});

describe('dummy describe', () => {
  // describeブロック内のテストにのみ作業する
  beforeEach(() => {
    console.log('beforeEach in describe');
  });

  test('dummy test 1 in describe', () => {
    console.log('test 1 in desc');
    expect(true).toBeTruthy();
  });

  test('dummy test 2 in describe', () => {
    console.log('test 2 in desc');
    expect(true).toBeTruthy();
  });
});
```

このテストを実行すると、以下の順に処理が実行される。  
`"beforeEach"`は常に呼び出され、`"beforeEach in describe"`は`describe`ブロック内でのみ呼び出されていることがわかる。
1. beforeEach
1. test 1
1. beforeEach
1. test 2
1. beforeEach
1. beforeEach in describe
1. test 1 in desc
1. beforeEach
1. beforeEach in describe
1. test 2 in desc

#### describeおよびtestブロックの実行順序
[公式](https://jestjs.io/docs/ja/setup-teardown#describe-%E3%81%8A%E3%82%88%E3%81%B3-test-%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%AE%E5%AE%9F%E8%A1%8C%E9%A0%86%E5%BA%8F)に`console.log()`を埋め込んだ具体的コードあり
