# 💎 Kotools Facet

![Status: Early Development][badge-status]

> One model, many facets.

Kotools Facet is a Kotlin SDK that removes data class duplication and mapper
boilerplate. Declare a class once, and the SDK generates projections at
compile-time.

## 😩 Problem

In a typical Kotlin project, a single concept needs a parallel data structure to
communicate with external systems (like HTTP or a database).

```kotlin
data class User(
    val id: Int,
    val email: String,
    val firstName: String,
    val lastName: String,
    val passwordHash: String
) {
    fun toDto(): UserDto = UserDto(
        id = id,
        email = email.lowercase(),
        displayName = "$firstName $lastName"
    )
}

data class UserDto(
    val id: Int,
    val email: String,
    val displayName: String
)
```

The two classes differ, but most of this code only repeats `User`. This pattern
leads to:

- **Boilerplate code**: Data classes and mappers written by hand, even for
  properties that are plain copies.
- **Maintenance burden**: A single property change must be repeated in every
  class and every mapper.

## 💡 Solution

With Kotools Facet, the _faceted class_ is the only model and holds its
perspectives (_facets_). A facet only describes what differs.

```kotlin
@Faceted
data class User(
    val id: Int,
    val email: String,
    val firstName: String,
    val lastName: String,
    val passwordHash: String
) {
    object Dto : Facet<User>() {
        val email = map { it: String -> it.lowercase() }
        val firstName = hide()
        val lastName = hide()
        val passwordHash = hide()
        val displayName = compute { "${it.firstName} ${it.lastName}" }
    }
}
```

At compile-time, each _facet_ yields a _projection_. For the `Dto` _facet_
above, the SDK generates this class and this function:

```kotlin
data class UserDto(
    val id: Int,
    val email: String,
    val displayName: String
)

fun User.toDto(): UserDto = UserDto(
    id = this.id,
    email = User.Dto.email.projectedValue(this.email),
    displayName = User.Dto.displayName.projectedValue(this)
)
```

You then use it like any other Kotlin code:

```kotlin
val user = User(
    id = 1,
    email = "Jane.Doe@example.org",
    firstName = "Jane",
    lastName = "Doe",
    passwordHash = "5f4dcc3b"
)

val dto = user.toDto()
println(dto) // UserDto(id=1, email=jane.doe@example.org, displayName=Jane Doe)
```

A projection copies every property by default. _Property operations_ change
that:

- `map` transforms the value of a property. It receives that value.
- `hide` excludes a property from the projection.
- `compute` adds a property that the faceted class doesn't have. It receives the
  faceted class instance.

Invalid operations fail the build. For example, if `email` is no longer a
`String`, its `map` operation must be updated.

> [!NOTE]
> Generated names and functions are a design proposal. Tell us what you would
> change in the [Give Feedback](#-give-feedback) section.

See the [glossary] for the vocabulary used here.

This solution provides several benefits:

- **Single source of truth**: `User` is declared once. No parallel data classes
  and mappers to maintain.
- **Easy maintenance**: Plain copies follow `User` automatically.
- **No silent mistakes**: An operation that no longer matches `User` fails the
  build.

> [!NOTE]
> Kotools Facet is not just another mapper generator. Classic mapper generators
> answer _"How do I convert A to B?"_. Kotools Facet answers _"Why do I need B
> at all?"_.

## 💬 Give Feedback

Kotools Facet is in early development, and v1.0.0 is shaped by what Kotlin
developers need. Join the [discussion][feedback-discussion].

To follow the project and be notified of the first release, watch this
repository (**Watch** > **Custom** > **Discussions**).

<!----------------------------------- LINKS ----------------------------------->

[badge-status]: https://img.shields.io/badge/Status-Early%20Development-orange.svg
[feedback-discussion]: https://github.com/kotools/facet/discussions/6
[glossary]: GLOSSARY.md
