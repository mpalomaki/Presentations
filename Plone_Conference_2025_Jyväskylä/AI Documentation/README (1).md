# AI-Driven Documentation Workflows

> Materials for Plone Conference 2025 talk on AI-assisted documentation generation

**Author:** Mack Palomäki with AI assistance  
**Version:** 1.0.0  
**Date:** 2025-10-15  
**License:** MIT  
**Conference:** Plone Conference 2025, Jyväskylä, Finland

---

## Overview

This repository contains the complete materials for a 30-minute conference talk demonstrating practical workflows for AI-assisted documentation in Plone and Volto projects. The approach is based on 1000+ hours of real AI collaboration experience and focuses on honest assessment of both capabilities and limitations.

## Contents

### Presentation

- **`ai-documentation-workflows-plone2025-v1.0.0.pptx`** - Main presentation (30 slides)
  - Professional design with tech-focused color scheme
  - Clear structure: Problem → Rules → Prompts → Demo → Practice
  - Proper spacing and line breaks for readability

### Documentation

- **`babel_core_architecture.md`** - Example AI-generated architecture documentation
  - Real output from AI with honest self-critique
  - Shows both strengths (structural analysis) and weaknesses (performance claims)
  - Demonstrates what requires human review

- **`presentation-overview.md`** - Complete breakdown of all slides
  - Timing guidance for 30-minute delivery
  - Speaker notes and key messages
  - Audience engagement points

- **`presenter-quick-reference.md`** - Cheat sheet for delivery
  - Key messages to memorize
  - Timing checkpoints
  - Q&A preparation
  - Backup plans

### Collaboration Rules

- **`collaboration-rules-mandatory_reading.md`** - Core AI collaboration principles
  - 11 rules from 1000+ hours of experience
  - Prevents loops, hallucinations, and wasted time
  - Required reading for effective AI documentation work

### License

- **`LICENSE.txt`** - MIT License

---

## Quick Start

### For Presenters

1. Read `presenter-quick-reference.md` first
2. Review `presentation-overview.md` for full details
3. Practice with the actual `babel_core_architecture.md` during demo section
4. Have `collaboration-rules-mandatory_reading.md` available to reference

### For Attendees

1. Start with the presentation slides
2. Read `collaboration-rules-mandatory_reading.md` - this is the foundation
3. Use the prompt templates from Slide 15 as starting points
4. Examine `babel_core_architecture.md` to see real AI output with critique

---

## Key Concepts

### Core Principle

> **Time is finite. Loops are wasteful. Facts matter. Everything else is noise.**

### The Workflow

1. Developer writes code + creates prompt
2. AI generates initial documentation
3. Developer reviews for accuracy (15-30 min)
4. Developer adds missing context
5. Validate technical claims
6. Include docs in PR with code
7. Review both code AND docs together

### Critical Rules

- **Documentation First** - Always check official docs before generating
- **No False Certainty** - AI must state uncertainties explicitly
- **Success = Functional** - Documentation must describe working code
- **Loop Detection** - Stop and reassess if repeating patterns

### Time Savings

- Traditional approach: ~5 hours
- AI-assisted approach: ~1.7 hours
- **66% time reduction** (includes human review time)

---

## Prompt Templates

### Architecture Overview
```
"Create an architecture overview document for this [module name].

Include: component relationships, data flow, integration points.

Format: Markdown with code examples.

State what you're uncertain about."
```

### API Reference
```
"Generate API docs for [module]. 

Include all public functions with params, return types, examples from docstrings."
```

### Inline Comments
```
"Add verbose comments to this code for junior developers. 

Explain WHY, not just what. Include edge cases."
```

### Migration Guide
```
"Compare v1 vs v2 APIs. 

List breaking changes, deprecated features, migration steps with code examples."
```

---

## Reducing Hallucinations

1. Require AI to cite sources (line numbers, function names)
2. Ask AI to state uncertainties explicitly
3. Validate claims against source code
4. Run doctests automatically
5. Compare generated docs against actual API
6. Use schema validation for structured data

---

## Integration with Existing Tools

- **Sphinx**: AI-generated .rst files
- **Plone Documentation Portal**: Structured content
- **GitHub Actions**: Automated doc generation on PR
- **Pre-commit hooks**: Docstring validation
- **CI/CD**: Link checking, API validation

---

## Version History

### v1.0.0 (2025-10-15)
- Initial release for Plone Conference 2025
- 30-slide presentation with proper spacing
- Complete documentation suite
- MIT license
- Includes collaboration rules from 1000+ hours experience

---

## Usage Rights

All materials in this repository are released under the MIT License. You are free to:

- ✅ Use these materials in your own presentations
- ✅ Adapt the templates for your projects
- ✅ Share with your team
- ✅ Modify and improve

We only ask that you:
- Provide attribution to Mack Palomäki
- Keep the MIT license intact
- Share improvements back with the community

---

## What AI Generated vs. Human Created

### AI Generated (with human review)
- Initial structure of `babel_core_architecture.md`
- Presentation slide content and layout
- Documentation templates and examples

### Human Created
- `collaboration-rules-mandatory_reading.md` (based on real experience)
- Overall workflow design
- Critical assessment of AI limitations
- Validation requirements
- Version control and licensing decisions

### Collaborative (AI + Human)
- Final presentation design and spacing
- All documentation files (AI draft → human review/edit)
- Prompt templates (AI suggestions → human refinement)

---

## Contact & Contributions

**Presenter:** Mack Palomäki

**Found an issue or have improvements?**
- These materials are meant to be living documents
- Contributions welcome
- Share your own AI documentation experiences

---

## Acknowledgments

- Plone Conference 2025 organizers
- Plone and Volto communities
- Everyone who shared their AI documentation experiences
- The developers who maintain Babel (used in the demo)

---

## Additional Resources

**For Plone/Volto Documentation:**
- Plone Documentation Portal: https://docs.plone.org/
- Volto Documentation: https://docs.voltocms.com/

**For AI Prompting:**
- Anthropic's prompting guide: https://docs.anthropic.com/
- OpenAI's best practices: https://platform.openai.com/docs/guides/prompt-engineering

**For Documentation Best Practices:**
- Write the Docs: https://www.writethedocs.org/
- Diátaxis Framework: https://diataxis.fr/

---

## License

MIT License - Copyright (c) 2025 Mack Palomäki

See LICENSE.txt for full details.

---

**Remember:** AI is a tool, not a replacement. The goal is to shift the burden from manual documentation to quick review and validation, allowing developers to focus on code while maintaining high-quality docs.
