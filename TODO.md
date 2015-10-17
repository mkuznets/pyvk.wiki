* Python 2 compatibility
* Add special cases for methods
  * that don't return `response` key (or JSON at all)
  * that are (not) suitable for `reqn`
* Authorisation
  * Print text of errors from login pages
  * Specify all `Unpredictable behavior` errors
* Documentation
  * Docstrings for public methods
  * README
* Use `logging` for messages and errors
* Use `appdirs` to choose correct config/cache directory on any platform
* Upload to PyPI
  * Semantic versioning
  * License
* Methods for easy photo uploading
* Tests
  * Cases for broken authorisation
  * Cases for API calls
