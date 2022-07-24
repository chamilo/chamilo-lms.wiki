# Moodle import

This page was originally maintained here: https://support.chamilo.org/projects/chamilo-18/wiki/Moodle_import and is now the most updated here below.

## Moodle course import feature

The Moodle course import feature can be found inside the maintenance tool of any Chamilo course, starting from version 1.11. It is meant to support content from Moodle 2.7, but it is very likely it will support a much larger range of Moodle version given the fact that this format changed very little over time.

This page acts as a central reference for any progress made on this import feature. At the moment, the course importer supports the following data sets, depending on the Chamilo version.

### Chamilo 1.11.0

* Documents (Moodle's "Resources", "Label" and "Pages")
* Links
* Forums
* Exercises (The question types supported are Essay, Matching, Multichoice, ShortAnswer, TrueFalse)
* Glossary
* Scorms
* Assignments

* A section from Moodle is imported as a learnpath with the elements that include.
* A lesson or scorm from Moodle is imported as a new learnpath in Chamilo.