## How it works

### Client Side 

VoCol in client-side deals with commit event by enforcing users to realize specific requirements before pushing changes to the remote repository. Pre-commit hook get the modified files and sent to a listening service on VoCol server where these files are checked for syntax errors. Users do not have to install any tool on their machines. They just have to apply a pre-commit hook as described in [VoCol on local machine](#vocol-on-local-machine). User is allowed to push the modified vocabulary files to the remote repository only if syntax validation succeeded. 

### Server Side

In server-side, VoCol performs several tasks related to validation and publication in human and machine comprehensible formats. These tasks facilitates collaboration between team members and ensure delivering high quality vocabularies. 

**Triggering the Changes on Repository** Repository services like: *GitHub*, *GitLab* and *BitBucket* are places where vocabulary is hosted. Users contribute directly to vocabulary development by using web frontends. Web hooks mechanism fires when certain events, such as push, occurs to the repository. Repository services send a payload event with information about last commit to an external server using *PubSubHubbub* protocol. VoCol on server-side receives the payload event which triggers every push and run specific actions as a result. 

**Validation and Error Reporting** After a payload event is received, a pulling process of vocabulary is started. Once it is done, VoCol starts validation of each turtle file for syntactic errors by using tools like: *Rapper* or *Jena Riot*. In case the validation fails, the information about filename, line number and the error type are provided and an HTML document is created that lists detailed errors found recently.

**Publishing Artefacts for Humans and Machines** After syntax validation process has been passed successfully, different artefacts are published and can be accessed publicly from interested parts. First, a human-readable HTML representation of vocabulary is generated using tools like: *Schema.org* or *Widoco*. In addition, *Turtle*, *RDF/XML* and *NTriple* are generated as machine comprehensible formats. VoCol serve these through a web server configured to perform content negotiation according to the best practices for publishing vocabularies. For visualization purposes, the *WebVOWL* is used,to create graphical depictions for vocabulary elements by implementing the Visual Notation for OWL Ontologies (VOWL). Furthermore, a *SPARQL* endpoint service using *Jena Fuseki* is provided. Users will be able to perform *SPARQL* queries and export results in different formats. In case of existing *semantic diffs* between previous and current version of vocabulary, an evolution report is generated using tool *Owl2VCS*. All of the above mentioned actions will be performed for main branch, whereas, for all other branches Syntax Validation Report and Documentation Generation will be generated.


