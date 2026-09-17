Sometimes we need to reference other web-sources and other media in our articles and documentation, depending on the nature of the document and the reference itself, we should use a suitable reference-style. these guidelines are for designsystemet.no and takes our [pattern for how to write links (Designsystemet)](https://designsystemet.no/no/patterns/external-links) into consideration. 

References should provide enough information for readers to identify, find and evaluate the source. For online sources this will normally include a descriptive title, the source or publisher, year published (if known) and a link.

### Offline or not free

Some references may not be available online, such as books, printed publications, internal reports or content behind a paywall. In these cases, provide enough information for readers to identify the source, such as author, publication year, publisher, DOI or ISBN where relevant.

### Annotations

For some references we need to provide some reasoning for why it is used (annotation). If we know the published year of the linked to content, we can also add this to the link-text.

## References inline

**Inline references in paragraphs follow the pattern:**

`[title or description of the referenced content (source)](url)`

would result in:
... [pattern for how to write links (Designsystemet)](https://designsystemet.no/no/patterns/external-links) ...

**Inline references directly after a paragraph or at the end of a bulleted point**

These references can in some instances also include a short description of why it is used

```
- [title or description of the linked-to content (source)](url)
```

or 

```
<span data-size="sm">
[title or description of the linked-to content (source)](url)
</span>
```

or, if more context or description is needed:

```
- [title or description of the linked-to content (source)](url)
The reference is relevant because...
```

or 

```
<span data-size="sm">
[title or description of the linked-to content (source)](url)
The reference is relevant because...
</span>
```
Would result in, for example:

- [Pattern for how to write links (Designsystemet, 2025)](https://designsystemet.no/no/patterns/external-links).
This pattern describe why we should include both contextual understandable description for a link, and if not an same-website link, it should also convey the linked to domain (or if well-known, the name of the content owner).

## Reference at the end of content

Sort your links into two or three categories to give the reader a quick overview:
- "Standards and rules" (or just "Standards"): These are the laws, patterns, standards, like WCAG or the HTML-spec.
- "Insights and knowledge": These are the sources that are built on testing, user testing, desk-studies and are including reasoning. References in the "Insights and knowledge" category often benefit from a short annotation explaining the relevance of the source.
- "Relevant solutions and how it is done" (or just "Relevant solutions"): These are examples from other design systems, or sources that have been used for reference

Do not sort in categories if you end up with only one or two references per category.

For a longer list of categories you could have something like this:

```
## References and further reading

### Standards
- Reference 1 (Source, year)
- Reference 2 (Source)
Reference 2 annotation.
- Reference 3 (Source, year)

### Insights and knowledge
- Reference 4 (Source)
Reference 4 annotation.
- Reference 5 (Source, year)
Reference 5 longer annotation.
- Reference 6 (Source, year)
Reference 6 annotation.

### Relevant solutions
- Reference 7 (Source)
Reference 7 annotation
```

A complete example:

````
## References and further reading

### Standards and rules

- [WCAG: 2.5.3 Label in Name (W3C)](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)

- [HTML Living Standard (WHATWG)](https://html.spec.whatwg.org/)

### Insights and knowledge

- [Icon Usability (Nielsen Norman Group, 2014)](https://www.nngroup.com/articles/icon-usability/)
  Universally recognised icons are rare. Most icons benefit from a visible text label.

- [Icons Need Labels (Nielsen Norman Group, 2024)](https://www.nngroup.com/articles/icon-usability/)
  Summarises more recent research on icon recognition and icon comprehension.

- Design for a Better World: Meaningful, Sustainable, Humanity Centered (Don Norman, MIT Press, 2023)
  Suggest shifting to a humanity perspective, rather than only human-centric.

### Relevant solutions

- [GOV.UK Design System (Government Digital Service)](https://design-system.service.gov.uk/)

- [USWDS (U.S. Web Design System)](https://designsystem.digital.gov/)
````
could look like this:

## References and further reading

### Standards and rules

- [WCAG: 2.5.3 Label in Name (W3C)](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)

- [HTML Living Standard (WHATWG)](https://html.spec.whatwg.org/)

### Insights and knowledge

- [Icon Usability (Nielsen Norman Group, 2014)](https://www.nngroup.com/articles/icon-usability/)
  
  Universally recognised icons are rare. Most icons benefit from a visible text label.

- [Icons Need Labels (Nielsen Norman Group, 2024)](https://www.nngroup.com/articles/icon-usability/)
  
  Summarises more recent research on icon recognition and icon comprehension.

- Design for a Better World: Meaningful, Sustainable, Humanity Centered (Don Norman, MIT Press, 2023)
  
  Suggest shifting to a humanity perspective, rather than only human-centric.

### Relevant solutions

- [GOV.UK Design System (Government Digital Service)](https://design-system.service.gov.uk/)

- [USWDS (U.S. Web Design System)](https://designsystem.digital.gov/)