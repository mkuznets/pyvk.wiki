* Python 2 compatibility
* Add special cases for
  * methods that don't return `response` key (or JSON at all) (may be handled dynamically)
  * methods that are (not) suitable for `reqn`
  * different max `count` in methods supporing `reqn` (may be handled dynamically)
  * errors allowing to recover (if any)
* Authorisation
  * Print text of errors from login pages
  * Specify all `Unpredictable behavior` errors
* Documentation
  * Docstrings for public methods
  * README
* Upload to PyPI
  * Semantic versioning
  * License
* Use `logging` for messages and errors
  * Callbacks for notifications
* Toggle user prompt for password/captcha. Log these events.
* Use `appdirs` to choose correct config/cache directory on any platform
* Increase permission level automatically (as mildly-unsafe option)
* Methods for easy photo uploading
* Tests
  * Cases for broken authorisation
  * Cases for API calls
* Verify `reqn` algorithm, add pre- and postconditions
* Implement frequent calls (such as in `reqn`) via `execute`
* Ideally
  * avoid external dependencies as much as possible
  * formalise API somehow to generate random calls
  * Add REPL with autocomplete