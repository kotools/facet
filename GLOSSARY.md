# 📖 Glossary

Kotools Facet introduces its own vocabulary for describing the relationship
between a class and its projections. A faceted class declares facets. Each facet
yields one projection.

This page is the canonical reference for that vocabulary. Other documentation
can rely on these terms instead of redefining them.

## 🧩 Terms

- **Faceted class**: A class that declares its own facets.
- **Faceted constructor**: The primary constructor of a faceted class.
- **Faceted property**: A property in a faceted constructor.
- **Faceted property type**: The type declared for a faceted property.
- **Facet**: A named perspective on a faceted class.
- **Projection**: A class generated from a facet.
- **Projected property**: A primary-constructor property of a projection.
- **Projection mapper**: A generated function that converts between a faceted
  class and a projection.
