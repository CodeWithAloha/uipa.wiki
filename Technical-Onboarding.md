> Note: This document's purpose is meant to serve as a technical onboarding guide for new developers to the UIPA.org project. For a top level view of the project, consider [starting here](https://github.com/CodeWithAloha/uipa/wiki).

# Overview

UIPA.org is powered by two main @CodeWithAloha repositories, [CodeWithAloha/froide](https://github.com/codewithaloha/froide) and [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa). A quick diagram as to how these interact:

```mermaid
flowchart TD
    UIPA.org-- Custom Froide Theme -->uipa
    uipa-- Underlying Froide App -->froide
```

"Froide" (stemming from "Freedom of Information de", de for Germany), is a Freedom of Information portal software written in Python with Django. It uses a few built-in Django key features, such as an Admin interface to manage and update entities and user management and authentication. For more information about froide, check out [the docs](https://froide.readthedocs.io/en/latest/about/) and/or [the repository](https://github.com/okfde/froide).

In simple terms, [CodeWithAloha/froide](https://github.com/codewithaloha/froide) is the core repo while [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa) applies a theme on top of it. In which case, it is _very_ likely any work you take on will be done in CodeWithAloha/uipa, and not CodeWithAloha/froide. See [Theming Froide](https://froide.readthedocs.io/en/latest/theming/) for a quick explanation.

Since this is a project with some history, there are various old artifacts present in each of the repositories. Today, the layout of the repositories is as follows:

**CodeWithAloha/uipa Branches** 
- `main` - Containing the code for the new and updated UIPA.org theme, this contains a new pull from the repo https://github.com/okfde/froide-theme
- `master` - Last touched by @ryankanno as of 2018, should be feature complete and contain the features added on top of the initial fork

**CodeWithAloha/froide Branches**
- `main` - Contains the code of a fresh pull from core repo of https://github.com/okfde/froide
- `master` - Last touched by @ryankanno as of 2018, the code of the current portal

> Note: As part of the revamping UIPA.org project, we are planning on pulling updated versions of both forks. This is so we can absorb new features, bugfixes, and patches naturally.
