> Note: This document's purpose is meant to serve as a technical onboarding guide for new developers to the UIPA.org project. For a top level view of the project, start with the [Wiki](https://github.com/CodeWithAloha/uipa/wiki).

# Need help or want to discuss things?

The `#project-uipa` channel in the [codewithaloha.slack.com](https://codewithaloha.slack.com/) is the right place to chat.

# How can I help?

Our **project board**, [UIPA.org Development Board](https://github.com/orgs/CodeWithAloha/projects/14), is how we keep track of the work to be done. It can be difficult to understand all of the [issues](https://github.com/CodeWithAloha/uipa/issues/43) so this **project board** will be kept up to date so we can all see what needs to be done and what's being worked on.

If you are setting up your development environment for the first time, please follow the [Setting Up Your Development Environment](#setting-up-your-development-environment) section below.

# Overview

Froide is a Freedom of Information portal software written in Python using the Django framework. It uses the built-in Django Admin interface to manage and update entities. User management and authentication are also handled by the Django framework. 

The name, _Froide_, comes from "Freedom of Information de" where _de_ stands for Germany. 

For more information about Froide, check out its [docs](https://froide.readthedocs.io/en/latest/about/) and [repository](https://github.com/okfde/froide).
> [!Caution]
> Unfortunately, the docs are stuck in 2018 as can be seen by the reference to Django 1.11 (the last version to support Python 2.7) vs 5.0.3 (released 03/04/2024).

If you aren't familiar with Django, some of the commands used can be explained by referring to https://docs.djangoproject.com/en/4.2/ref/django-admin/. It is preferrable to use `python manage.py` instead of `django-admin` because it is more specific to the project that you are currently working on.

UIPA.org is built from the core repo is [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa) which is a modified Froide theme. The theme pulls in the portal software [CodeWithAloha/froide](https://github.com/codewithaloha/froide) which is a modified Froide. `uipa` pulls in `froide` when the Python requirements are installed.

For the most part, you'll be working with `CodeWithAloha/uipa`, and not `CodeWithAloha/froide`. See [Theming Froide](https://froide.readthedocs.io/en/latest/theming/) for a quick explanation.

This is how this all works together:

```mermaid
flowchart LR
    t1[Froide Theme]
    a1[/fork/]
    u1[uipa theme]
    f1[Froide]
    a2[/fork/]
    u2[uipa froide]
    a3[/install requirements/]
    u3[working code base]
    t1 --> a1 --> u1
    f1 --> a2 --> u2
    u1 --> a3
    u2 --> a3
    a3 --> u3
```


Since this is a project with some history, there are various old artifacts present in each of the repositories. The UIPA.org repositories are:
- [CodeWithAloha/uipa](https://github.com/codewithaloha/uipa)
  - `main` branch - Contains the code for the new and updated UIPA.org theme including a fresh pull from https://github.com/okfde/froide-theme
  - `master` branch - Last touched by @ryankanno as of 2018, should be feature complete and contains the features added on top of the initial fork
- [CodeWithAloha/froide](https://github.com/codewithaloha/froide)
  - `main` branch - Contains the code from a fresh pull of https://github.com/okfde/froide
  - `master` branch - Last touched by @ryankanno as of 2018, the code of the current portal

> Note: As part of the revamping UIPA.org project, we are planning on pulling updated versions of both forks. This is so we can absorb new features, bugfixes, and patches naturally.

If you are wondering what this looks like in practice (other than UIPA.org), https://fragdenstaat.de/ and it's related code repository: https://github.com/okfde/fragdenstaat_de/ is a good place to start. This is an up to date platform that uses the same froide-theme/froide relationship, so if you are wondering if something is possible, take a peek and see how that repo does it.

# Getting Started

## Setting Up Your Development Environment

Set up your development environment by following the [Development](https://github.com/codewithaloha/froide#development) section in the [CodeWithAloha/froide](https://github.com/codewithaloha/froide) repository.

### Notes for https://github.com/codewithaloha/froide at commit 5584e46

As of 03/112024, you should be able to get a running website.

- Python 3.8 (end of life 10/2024)
  - You should be able to follow all of the steps in the [Instructions](https://github.com/codewithaloha/froide#instructions-1) section of the [The Backend](https://github.com/codewithaloha/froide#the-backend).

- Python 3.12 (released 10/02/2023)
  - You'll need to change some of the versions specified in `requirements-test.txt`. Included is a change to use the latest version of Django 4.2.

  ```
  froide (main)$ git diff requirements-test.txt
  diff --git a/requirements-test.txt b/requirements-test.txt
  index de4e71bd..3c9958be 100644
  --- a/requirements-test.txt
  +++ b/requirements-test.txt
  @@ -8,7 +8,7 @@
       # via -r requirements.in
   -e git+https://github.com/okfde/pygtail.git@3be17b00f55781caba62d589bcf8aceb0805a58c#egg=pygtail
       # via -r requirements.in
  -aiohttp==3.8.4
  +aiohttp
       # via geoip2
   aiosignal==1.3.1
       # via aiohttp
  @@ -27,7 +27,7 @@ attrs==23.1.0
       #   jsonschema
   beautifulsoup4==4.12.2
       # via -r requirements-test.in
  -billiard==3.6.4.0
  +billiard
       # via celery
   black==23.3.0
       # via -r requirements-test.in
  @@ -35,7 +35,7 @@ bleach==6.0.0
       # via -r requirements.in
   brotli==1.0.9
       # via fonttools
  -celery==5.2.7
  +celery>5.2.7
       # via
       #   -r requirements.in
       #   django-celery-beat
  @@ -94,7 +94,7 @@ distlib==0.3.6
       # via virtualenv
   dj-database-url==2.0.0
       # via -r requirements.in
  -django==4.2.1
  +django~=4.2
       # via
       #   -r requirements.in
       #   channels
  @@ -126,7 +126,7 @@ django-celery-beat==2.5.0
       # via -r requirements.in
   django-celery-email==3.0.0
       # via -r requirements.in
  -django-configurations==2.4.1
  +django-configurations>=2.4.2
       # via -r requirements.in
   django-contrib-comments==2.2.0
       # via -r requirements.in
  @@ -226,7 +226,7 @@ freetype-py==2.3.0
       # via
       #   reportlab
       #   rlpycairo
  -frozenlist==1.3.3
  +frozenlist
       # via
       #   aiohttp
       #   aiosignal
  @@ -234,7 +234,7 @@ future==0.18.3
       # via django-json-widget
   geoip2==4.7.0
       # via -r requirements.in
  -greenlet==2.0.1
  +greenlet>=3
       # via playwright
   html5lib==1.1
       # via weasyprint
  @@ -264,11 +264,11 @@ jsonschema==4.17.3
       #   drf-spectacular
   jwcrypto==1.4.2
       # via django-oauth-toolkit
  -kombu==5.2.4
  +kombu>5.2.4
       # via celery
   libcst==0.4.9
       # via monkeytype
  -lxml==4.9.2
  +lxml
       # via
       #   -r requirements.in
       #   feedgen
  @@ -313,7 +313,7 @@ pbr==5.11.1
       # via -r requirements-test.in
   phonenumbers==8.13.11
       # via -r requirements.in
  -pikepdf==7.0.0
  +pikepdf
       # via
       #   -r requirements.in
       #   django-filingcabinet
  @@ -329,7 +329,7 @@ platformdirs==3.5.1
       # via
       #   black
       #   virtualenv
  -playwright==1.33.0
  +playwright
       # via pytest-playwright
   pluggy==1.0.0
       # via pytest
  @@ -337,10 +337,8 @@ pre-commit==3.3.2
       # via -r requirements-test.in
   prompt-toolkit==3.0.38
       # via click-repl
  -psycopg[binary]==3.1.9
  +psycopg[binary]
       # via -r requirements.in
  -psycopg-binary==3.1.9
  -    # via psycopg
   pycairo==1.23.0
       # via rlpycairo
   pycodestyle==2.10.0
  @@ -411,7 +409,7 @@ pytz==2023.3
       #   django-timezone-field
       #   djangorestframework
       #   icalendar
  -pyyaml==6.0
  +pyyaml
       # via
       #   drf-spectacular
       #   libcst
  ```
- Python 3.9, 3.10, and 3.11
  - You can try using the all of the same changes to `requirements-test.txt` as Python 3.12 or selectively adding them as you hit build errors for various packages. For example: `ERROR: Failed building wheel for greenlet`.

- We are using `Django 4.2` so refer to the [Django 4.2 Documentation](https://docs.djangoproject.com/en/4.2/) with suggestions for [First steps](https://docs.djangoproject.com/en/4.2/#first-steps) and links to tutorials. The mainstream support for `Django 4.2` ended 12/04/2023 but extended support will end after April 2026.

When you install dependencies for the project, `pip` reads the `requirements-test.txt` file and tries to figure out all of the dependency relationships based on the the versions that are specified in `requirements-test.txt`. Relaxing the version specification lets `pip` find versions that work with the versions of Python and all of the packages that you are using.


## Work on an issue

The work that needs to be done for UIPA.org is described in the [[INITIATIVE] A new and improved UIPA.org](https://github.com/CodeWithAloha/uipa/issues/43) issue. Details are linked to issues grouped into bodies of work by labels (Epics, Tasks, etc.) related to the scope of the work. You can click through the various issues to see how everything will eventually fit together. Most of the time, you will be picking up a "Task" which will lead into a larger "Epic". These "Epic"s focus on delivering larger bodies of work, while tasks focus on individual work items. For a brief explanation of epics, tasks, etc. see Atlassian's ["Stories, epics, and initiatives"](https://www.atlassian.com/agile/project-management/epics-stories-themes).

To start working on a task, go to the [project board](https://github.com/orgs/CodeWithAloha/projects/14/views/1), pick one from the "TODO" column, and assign it to yourself. If you're going to work on a task that someone else is already assigned to, check with them about working together, and then either one can assign you to that task. There can be multiple people assigned to a task.

# Related Items

- Froide's Documentation: https://froide.readthedocs.io/en/latest/
- Fragdenstaat_de's Code Repository: https://github.com/okfde/fragdenstaat_de
- Frequently Asked Questions about UIPA.org: https://uipa.org/help/faq/
