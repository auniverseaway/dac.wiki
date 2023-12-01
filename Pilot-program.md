Getting a pilot customer is a critical next step.

### Pre-Pilot

* Authentication
* API
* Editing
* Browsing
* CRUD

### Post Pilot

* Authorization (ACLs)
* Search / indexing

### What makes a good pilot customer?

#### High volume of content
Storing large Word documents with embedded images can be difficult to manage at scale. Dark Alley stores docs separate from binaries which makes working with large volumes of content much easier.

#### Low ACL needs
While Dark Alley will need authentication before the pilot, fine grained access control is not part of the initial Dark Alley scope.

#### Untrained creators
Dark Alley's live preview feature means it pairs well with authors who may not be well versed in a site's block library and the features each block has. The natural experimentation that can happen as a result of live preview reduces the barriers of creation.

#### Isolated projects
Context shifting between Word authoring and Dark Alley authoring is not ideal. The projects (or sub projects) that use Dark Alley should be relatively isolated and authors should not have to use multiple authoring environments for docs.

### Pilot Candidates

1. Customer Stories - A smaller sub-section of business.adobe.com that has a relatively isolated creator base.
2. Adobe Marketing Hub - A product site that has extremely low volume of page content and no major ACL needs. The creators are largely engineers building shell pages to store SPAs.
3. HelpX - The volume of content (1.6m docs) combined with a longer go-live schedule combined with single source asset needs makes this project another good fit.
4. Events - Stitching mixed content sources together (Rainfocus, classically authored, etc.) makes great use of Dark Alley's API. The likely small and isolated authoring team would be another benefit.
