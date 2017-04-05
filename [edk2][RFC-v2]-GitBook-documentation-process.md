# Introduction

This RFC provide a proposal to create and maintain open source documents 
associated with the Tianocore project.  Markdown is a document source format
that is compatible with the patch review process that is currently used for
EDK II source changes.  [GitBook](https://www.gitbook.com) is a document
publishing service that uses Markdown as an input format and can generate 
published documents as web pages, PDF, MOBI, and EPUB and provide a GitHub
integration service that supports pulling Markdown sources from GitHub hosted
repositories.

There are several elements to this proposal:

* Update of the TianoCore Contribution Agreement from Version 1.0 to 
  Version 1.1 to cover open source documentation associated with the 
  TianoCore project.  The following is a link to the revised agreement.

  https://github.com/tianocore-docs/edk2-TemplateSpecification/blob/master/CONTRIBUTIONS.txt

* New license for TianoCore documentation source files and TianoCore published
  documents.  The following is a link to the license that is based on the 
  [FreeBSD Documentation License](https://www.freebsd.org/copyright/freebsd-doc-license.html):

  https://github.com/tianocore-docs/edk2-TemplateSpecification/blob/master/LICENSE.txt

* Use [TianoCore-Docs](https://github.com/tianocore-docs) GitHub organization to 
  host the GIT repositories for TianoCore documents.  The reason a new organization
  is being used is because the Gitbook services requires one GIT repository per
  document.  A separate organization separates the source code repositories from
  documentation repositories.

* Use [TianoCore Bugzilla](https://bugzilla.tianocore.org) to report document issues.
    + Add DocumentName as a required setting when reporting a document issue
    + Remove PackageName as a required setting when reporting a document issue

* Use the same patch review process that is used for EDK II source code to provide
  changes to TianoCore documents with the differences listed below.  This is a very
  brief summary.  A second RFC and/or Wiki page will cover the detailed process.

  1. Use `[repo-name PATCH]` tag in patch review emails.

      `[edk2][edk2-DecSpecification PATCH] Fix typo in Section 2.7`

  2. Use TianoCore Contribution Agreement 1.1 in commit message 

      `Contributed-under: TianoCore Contribution Agreement 1.1`

  3. Send email to edk2-devel to request creation of new document repository 
     and link the repository to the Gitbook publishing services.

      `[edk2][edk2-NewSpecification] Create repository for New Specification`

  5. Send email to edk2-devel to announce the creation of document release branch.

      `[edk2][edk2-DecSpecification] Create release/0.30 branch`

  6. The `master` branch of a document repository is always the latest DRAFT version
     of the document.

  7. Released versions of documents are always on a release branch with a naming
     convention of `release/x.yy`.

# Gitbook Example

The examples below are two versions of the _EDK II Template Specification_ with links
to the documents published using Gitbook and the link to the GitHub repository 
that contains the markdown sources of the _EDK II Template Specification_.

The first version is a DRAFT version of the _EDK II Template Specification_.  DRAFT
versions of documents are always on the master branch.  The second version is
released version of the _EDK II Template Specification_ at Revision 0.1.  Release
versions of documents are always on a release branch.

* **_EDK II Template Specification DRAFT_** \[
[HTML   ](https://www.gitbook.com/read/book/edk2-docs/edk-ii-template-specification),
[PDF    ](https://www.gitbook.com/download/pdf/book/edk2-docs/edk-ii-template-specification),
[Mobi   ](https://www.gitbook.com/download/mobi/book/edk2-docs/edk-ii-template-specification),
[ePub   ](https://www.gitbook.com/download/epub/book/edk2-docs/edk-ii-template-specification),
[Gitbook](https://www.gitbook.com/book/edk2-docs/edk-ii-template-specification),
[GitHub ](https://github.com/tianocore-docs/edk2-TemplateSpecification)
\] This document is a template that can be copied to start a new Tianocore Gitbook document.
It also provides examples for styles and formats commonly found in Tianocore specifications.

* **_EDK II Template Specification Revision 0.1_** \[
[HTML   ](https://edk2-docs.gitbooks.io/edk-ii-template-specification/content/v/release/0.1/),
[PDF    ](https://www.gitbook.com/download/pdf/book/edk2-docs/edk-ii-template-specification/v/release/0.1),
[Mobi   ](https://www.gitbook.com/download/epub/book/edk2-docs/edk-ii-template-specification/v/release/0.1),
[ePub   ](https://www.gitbook.com/download/mobi/book/edk2-docs/edk-ii-template-specification/v/release/0.1),
[Gitbook](https://www.gitbook.com/book/edk2-docs/edk-ii-template-specification),
[GitHub ](https://github.com/tianocore-docs/edk2-TemplateSpecification/tree/release/0.1)
\] This document is a template that can be copied to start a new Tianocore Gitbook document.
It also provides examples for styles and formats commonly found in Tianocore specifications.

# Resources

* [GitHub TianoCore](https://github.com/tianocore)
* [GitHub TianoCore-Docs](https://github.com/tianocore-docs)
* [TianoCore Bugzilla](https://bugzilla.tianocore.org)
* [GitBook](https://www.gitbook.com)
* [GitBook ToolChain Documentation](https://toolchain.gitbook.com/)
* [GitBook MarkDown](https://toolchain.gitbook.com/syntax/markdown.html)
* [GitBook Editor](https://www.gitbook.com/editor)
* [PlantUML](http://plantuml.com)
* [PlantUML Language Specification](http://plantuml.com/sitemap-language-specification)
