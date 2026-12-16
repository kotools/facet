# 📖 Glossary

Kotools Facet introduces its own vocabulary for describing the relationship
between a class and its projections.

This page is the canonical reference for that vocabulary. Other documentation
can rely on these terms instead of redefining them.

## 🧩 Terms

- **Faceted class**: A class that is the single source of truth for a concept.
- **Faceted constructor**: The primary constructor of a faceted class.
- **Faceted property**: A property in a faceted constructor.
- **Faceted property type**: The type declared for a faceted property.
- **Facet**: A named perspective on a faceted class.
- **Outgoing facet**: A facet that projects only from the faceted class to a
  projection.
- **Projection**: A class generated from a facet.
- **Projected property**: A primary-constructor property of a projection.
- **Projection mapper**: A generated function that converts between a faceted
  class and a projection.
- **Property operation**: A rule in a facet that makes its projection differ
  from the faceted class.
- **Facet property**: A property declared in a facet using a property operation.
- **Map**: A property operation that transforms the value of a faceted property.
- **Hide**: A property operation that excludes a faceted property from the
  projection.
- **Compute**: A property operation that adds a projected property absent from
  the faceted class.
