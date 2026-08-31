A breaking change is any change that requires consumers to modify their implementation when upgrading Designsystemet. Breaking changes are released only in **major** versions, following Semantic Versioning.

For Designsystemet, the public API includes all documented component APIs (including React and web components), CSS variables, design tokens, documented data attributes, accessibility behaviour, and Figma components.

## We treat the following as breaking
- Removing or renaming components, props, tokens, CSS variables, or documented data attributes without compatibility fallbacks.
- Changing documented HTML structure that consumers may depend on.
- Changing callback signatures or prop types.
- Significant visual changes that alter the documented appearance, behaviour, or layout of a component.

## Not breaking
We treat the following changes as not breaking:
- Bug fixes
- Internal refactoring
- Adding new features such as components, props, variants, tokens or configuration.
- Performance improvements
- Documentation updates
- Minor visual refinements that do not require consumer changes
- Changes to undocumented features, such as exported functions, config
- Changes to experimental/unstable features or components. Changes will be documented and notified when released.

## Backwards compatibility
We provide backwards compatibility whenever practical. When backwards compatibility is not possible, deprecate first when feasible and document the migration path.