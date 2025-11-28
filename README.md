# W3C Proposal: Standardized Signal for AI-Generated Content

## Abstract

This repository contains a proposal for a W3C Community Group to standardize a mechanism for web authors to declare the involvement of Artificial Intelligence (AI) in the creation of web content. As AI-generated content becomes ubiquitous, a clear, machine-readable signal is essential for browsers, search engines, assistive technologies, and researchers to understand the provenance of information on the web.

## The Proposal

We propose the standardization of a specific `<meta>` tag to indicate the level of AI involvement:

```html
<meta name="ai-generated" content="all|partially|none|unknown">
```

## Goals

1.  **Transparency**: Provide users with clear indicators when they are interacting with AI-generated content.
2.  **Control**: Enable search engines and crawlers to filter or label content based on its origin.
3.  **Standardization**: Replace ad-hoc, vendor-specific solutions with a unified, open standard.

## Documents

- [**Specification**](spec.md): The technical definition of the proposed meta tag and its values.
- [**Rationale & Academic Guidance**](rationale.md): A detailed analysis of the necessity of this standard, authored from a computer science perspective.
- [**Examples**](examples/): Usage examples.

## Status

This is an **unofficial proposal** and is not yet an endorsed W3C standard. We are seeking feedback from the community to refine this specification before formal submission.

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.
