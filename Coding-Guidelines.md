# Coding Guidelines

This document presents the coding guidelines and standard that everyone at Freewheel is expected to follow.

* [C++ Code](#c-code)

# C++ code

## Conventions

* All code and comments should use the U.S. English spelling and grammar.
* Names should be descriptive and avoid abbreviations except for the very common ones, especially when there are multiple interpretations. For example `NavMesh` is fine while `IntZone` (integer? interior? interactive?) is not.
* In your header files, include only what you need and forward declare the rest. This is especially useful to keep the build time somewhat reasonable.

### Classes

Name of classes should start with a noun and use a `PascalCase` format. For example, `Entity` and `CharacterComponent`.

The functions and variables should be placed in order of relevance for users of the class. They should be more interested in how to construct and operate the class than it's inner workings so the `public` section should appear first. Also try to limit the amount of `public`, `protected` and `private` sections within a class. Take special care in selecting which functions should be exposed to users and which should be hidden. If something is `public`, there's a chance people will (mis)use it and it will become harder to refactor.

Make proper use of `const` for class functions, it is useful for comprehension and tell the users that they can call a number of `const` functions in a row and in any order and the results will always be the same.

> **Unreal Specific**
>
> The Unreal Header Tool and editor require specific class name prefixes:
> * Templates are prefixed by `T`.
> * Classes that inherit from `UObject` are prefixed by `U`.
> * Classes that inherit from `AActor` are prefixed by `A`.
> * Classes that inherit from `SWidget` are prefixed by `S`.
> * Classes that are abstract interfaces are prefixed by `I`.
> * Other classes are usually prefixed by `F`.

### Enumerations

Name of enumerations should start with a noun and use a `PascalCase`. For example, `State` and `ActionType`.

Prefer strongly typed enums:

```cpp
enum class ActionType
{
    Walk,
    Jump,
    LeanLeft
};
```

Over traditional ones:

```cpp
enum ActionType
{
    AT_Walk,
    AT_Jump,
    AT_LeanLeft
};
```

> **Unreal Specific**
>
> An `UENUM` is prefixed by `E`.

### Functions

Name of functions should start with a verb and use a `PascalCase`. For example, `LoadObject` and `AddItem`.

Functions that return a `bool` should be asking a true/false question such as `IsVisible()` or `ShouldPresentFrame()` and not just `Empty()` that can be misleading (is it checking for emptiness or emptying it?).

When naming a function in a `class` or `struct`, it is valid to assume that the context is the object itself. For example, no need to have `Action::IsActionAllowed()` when `Action::IsAllowed()` is totally acceptable.

In classes, getters should only return something and not modify the object itself and thus should be `const`. Along the same lines, take special care in naming the functions. `GetResult()` implies accessing some result that's readily available. On the other hand, `ComputeResult()` indicates that some work will be done to return it so users will be more likely to cache it instead of calling the function multiple times in a row.

Make sure to pass in arguments as const reference (`const T&`) or const pointer (`const T*`) when the objects are not being modified by the function. Do not return `const T` objects, except for const reference (`const T&`) and const pointer (`const T*`), as it prevents the use of implicit move construction|assignment.

### Variables

Name of variables should use a `camelCase`. For example, `isValid`, `itemCount`, `m_Data` (member variable).

Declare a single variable per line as it helps readability.

> **Unreal Specific**
>
> Do follow the Unreal guidelines when exposing a variable to Blueprint. They use a `PascalCase` with the exception of bool values that are prefixed by `b`. For example, `ItemCount` or `bIsValid`.
>
> Make sure to use the Unreal standard types for portability: `bool`, `TCHAR`, `uint8`, `int8`, `uint16`, `int16`, `uint32`, `int32`, `uint64`, `int64`, `float`, `double`, `PTRINT`.
>
> When available, use the Unreal-specific containers and classes instead of the standard library.

## Language Syntax

In time, we will likely ship on multiple platforms so it's important to stick to standard language features instead of compiler-specific extensions. Of course, the ones that are being used by Unreal are acceptable. You can use:

* Range-Based-Loops.
* Move Semantics (UE uses `MoveTemp` instead of `std::move`).
* Lambdas.
* Compile-time assertions (`static_assert`).
* `override` and `final` - It is also strongly encouraged to use them.
* `nullptr`.
* Strongly typed enums (`enum class`).
* Default member initializers.

Limit the use of `auto` to a minimum.

The `using` keyword should be used only when the scope is limited to avoid unexpected issues (especially since Unreal is compiled using unity (aka blob) files).

> **Unreal Specific**
>
> The use of `namespace` is allowed, but be aware that the Unreal Build Tool doesn't support them for `UCLASS` and `USTRUCT`.

## Code Formatting

### Braces

Braces are placed on a new line. Always include braces in single-statement blocks. For example:

```cpp
if (!IsValid())
{
    return;
}
```

### If-Else

Also use braces for each case of an if-else statement. For example:

```cpp
if (value < 30)
{
    UE_LOG(LogTemp, Log, TEXT("This is a low value"));
}
else if (value < 70)
{
    UE_LOG(LogTemp, Log, TEXT("This is a medium value"));
}
else
{
    UE_LOG(LogTemp, Log, TEXT("This is a high value"));
}
```

### Indenting

Use spaces while indenting the code (1 tab == 4 spaces). Unreal uses tabs for indenting, but spaces are easier to work with when aligning or indenting constants or function parameters. There are a number of times where function declaration lines go over 200 characters in Unreal, this is something we would like to avoid as it doesn't help readability.

### Switch

Always:
* Add a comment when a case falls through to the next one.
* Include a `break` statement (unless there's a `return`).

For example:

```cpp
switch (someCondition)
{
    case 1:
        ...

        // Falls through

    case 2:
        ...
        break;

    case 3:
        ...
        return;

    case 4:
    case 5:
        ...
        break;

    default:
        break;
}
```

When switching on an `enum` value, it is a good idea to add a static assert so that people are reminded to update the `switch` statement when new entries are added. For example:

```cpp
switch (m_Operation)
{
    case Operation::Add;
        ...
        break;

    case Operation::Subtract:
        ...
        break;
}
static_assert((uint32)Operation::Count == 2, "Update the previous switch");
```

### Declarations

The pointer `*` (and reference `&`) should be part of the type, use:

```cpp
MyType* myType = nullptr;
```

Instead of:

```cpp
MyType * myType = nullptr;
MyType *myType = nullptr;
```

### Note 1

The `Prototypes` project contains an `.editorconfig` file to enforce some of these formatting guidelines.

### Note 2

When writing code in the Unreal engine itself (the UE5 project), please follow [Epic's Coding Standards](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/DevelopmentSetup/CodingStandard/).
