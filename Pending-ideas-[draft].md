These are some keywords ideas that were written down over time and needs to be developed, sorted and discussed, and then placed into the roadmap if selected.

- High availability backend: no more single node queue
- Integrated file versioning: serving git repositories instead of (or alongside with) webdav
- Abstract course and refactor existing features in : Course, Exam, LTI, ... with a set of supported features per type (Groups, audiences, ... are not relevant for all types)
- Migrate the YAML files to database to improve I/O and allow usage of a database-object model (mongoengine ?). Beware of the translation files that also have to be put in DB to avoid intempestive disk I/O.
- Refactor code to allow easy unit testing. That means isolating logic and rendering to the max and concentrate on logic testing first.
- Better handling of server protocol in init script (integrated, FCGI, WSGI, ...)
- Allow for rich feedback: returning files to the student in a proper and clean way, instead of base64 links, adding additional JS for animated feedback...
- Allow course administrators to see what audiences/groups the users belongs to from the main user page (#253).
- Automatic student assignements to groups