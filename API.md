## Contents

* [`enum ConditionType`](#enum-conditiontype)
* [`interface ConditionBody`](#interface-conditionbody)
* [`class Condition`](#class-condition)
  * [`public static createSync(body: ConditionBody): Condition`](#public-static-createsyncbody-conditionbody-condition)
  * [`public static createAsync(body: ConditionBody): Condition`](#public-static-createasyncbody-conditionbody-condition)
  * [`public check(...args: any[]): Promise<any> | any`](#public-checkargs-any-promiseany--any)
* [`const SKIP: symbol`](#const-skip-symbol)
* [`class DecisionTable`](#class-decisiontable)

## `enum ConditionType`

Type of condition.

#### Values
| Name    | Value                   | Description                                         |
|---------|-------------------------|-----------------------------------------------------|
| `SYNC`  | `'ConditionType.SYNC'`  | Synchronous condition (returns value directly)      |
| `ASYNC` | `'ConditionType.ASYNC'` | Asynchronous condition (returns value as `Promise`) |

## `interface ConditionBody`

Condition execution body function.

#### Arguments

| Name      | Type    | Description        |
|-----------|---------|--------------------|
| `...args` | `any[]` | Function arguments |

#### Returns

Value (for synchronous conditions) or `Promise` (for asynchronous conditions).

## `class Condition`

Condition - container class for functions which can receive any arguments and returns values to check.

### `public static createSync(body: ConditionBody): Condition`

Create synchronous condition.

#### Arguments

| Name   | Type                                        | Description                       |
|--------|---------------------------------------------|-----------------------------------|
| `body` | [`ConditionBody`](#interface-conditionbody) | Condition execution body function |

#### Returns

[`Condition`](#class-condition) instance.

### `public static createAsync(body: ConditionBody): Condition`

Create asynchronous condition.

#### Arguments

| Name   | Type                                        | Description                       |
|--------|---------------------------------------------|-----------------------------------|
| `body` | [`ConditionBody`](#interface-conditionbody) | Condition execution body function |

#### Returns

[`Condition`](#class-condition) instance.

### `public check(...args: any[]): Promise<any> | any`

Check condition (runs body and returns result).

#### Arguments

| Name      | Type    | Description                                                                |
|-----------|---------|----------------------------------------------------------------------------|
| `...args` | `any[]` | Function arguments ([`ConditionBody`](#interface-conditionbody) arguments) |

#### Returns

Value (for synchronous conditions) or `Promise` (for asynchronous conditions) - [`ConditionBody`](#interface-conditionbody) result;

## `const SKIP: symbol`

Special mark to skip condition checking.

## `class DecisionTable`

### `public static create(): DecisionTable`

Factory method, creates [`DecisionTable`](#class-decisiontable)