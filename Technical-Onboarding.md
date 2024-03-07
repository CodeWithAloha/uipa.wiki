> Note: This document's purpose is meant to serve as a technical onboarding guide for new developers to the UIPA.org project. For a top level view of the project, consider [starting here](https://github.com/CodeWithAloha/uipa/wiki).

### Need help or want to discuss things?

The `#project-uipa` channel in the [codewithaloha.slack.com](https://codewithaloha.slack.com/) is the right place to chat. If you are setting up your development environment for the first time, please follow one of the guides (_to be done_) to start contributing.

### How can I help?

The [UIPA.org Development Board](https://github.com/orgs/CodeWithAloha/projects/14) is how we keep track of the work to be done. It's a Github Task Board but let's call it our **project board**. It can be difficult to understand all of the [issues](https://github.com/CodeWithAloha/uipa/issues/43) so this **project board** will be kept up to date so we can all see what needs to be done and what's being worked on.

# Overview

Froide is a Freedom of Information portal software written in Python using the Django framework. It uses the built-in Django Admin interface to manage and update entities. User management and authentication are also handled by the Django framework. 

The name, _Froide_, comes from "Freedom of Information de" where _de_ stands for Germany. 

For more information about Froide, check out [the docs](https://froide.readthedocs.io/en/latest/about/) and/or [the repository](https://github.com/okfde/froide).

If you aren't familiar with Django, some of the commands used can be explained by referring to https://docs.djangoproject.com/en/4.2/ref/django-admin/. It is preferrable to use `python manage.py` instead of `django-admin` because it is more specific to the project that you are working on.

UIPA.org is powered by two main @CodeWithAloha repositories, [CodeWithAloha/froide](https://github.com/codewithaloha/froide) and [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa). A quick diagram as to how these interact:

```mermaid
flowchart TD
    UIPA.org-- Custom Froide Theme -->uipa
    uipa-- Underlying Froide App -->froide
```


In simple terms, [CodeWithAloha/froide](https://github.com/codewithaloha/froide) is the core repo while [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa) applies a theme on top of it. In which case, it is _very_ likely any work you take on will be done in CodeWithAloha/uipa, and not CodeWithAloha/froide. See [Theming Froide](https://froide.readthedocs.io/en/latest/theming/) for a quick explanation.

Since this is a project with some history, there are various old artifacts present in each of the repositories. Today, the layout of the repositories is as follows:

**CodeWithAloha/uipa Branches** 
- `main` - Containing the code for the new and updated UIPA.org theme, this contains a new pull from the repo https://github.com/okfde/froide-theme
- `master` - Last touched by @ryankanno as of 2018, should be feature complete and contain the features added on top of the initial fork

**CodeWithAloha/froide Branches**
- `main` - Contains the code of a fresh pull from core repo of https://github.com/okfde/froide
- `master` - Last touched by @ryankanno as of 2018, the code of the current portal

> Note: As part of the revamping UIPA.org project, we are planning on pulling updated versions of both forks. This is so we can absorb new features, bugfixes, and patches naturally.

If you are wondering what this looks like in practice (other than UIPA.org), https://fragdenstaat.de/ and it's related code repository: https://github.com/okfde/fragdenstaat_de/ is a good place to start. This is an up to date platform that uses the same froide/froide-theme relationship, so if you are wondering if something is possible/can be done, take a peek and see how that repo does it.

# Getting Started

> Note: If you are just looking to pick up a task and don't need an explanation, go to the [project board](https://github.com/orgs/CodeWithAloha/projects/14/views/1), pick a task from the "TODO" column, and assign it to yourself.

The work that needs to be done for UIPA.org is described in [[INITIATIVE] A new and improved UIPA.org](https://github.com/CodeWithAloha/uipa/issues/43). Details are linked to issues grouped into bodies of work. You can click through the various issues to see how everything will eventually fit together. Bodies of work are grouped by labels (Epics, Tasks, etc.) related to the scope of the work. For a brief explanation epics, taks, etc. see Atlassian's ["Stories, epics, and initiatives"](https://www.atlassian.com/agile/project-management/epics-stories-themes).

Most of the time, you will be picking up a "Task" which will lead into a larger "Epic". These "Epic"s focus on delivering larger bodies of work, while tasks focus on individual work items.

# Related Items

- Froide's Documentation: https://froide.readthedocs.io/en/latest/
- Fragdenstaat_de's Code Repository: https://github.com/okfde/fragdenstaat_de
- Frequently Asked Questions about UIPA.org: https://uipa.org/help/faq/
