# High level description

Common Cartridge export of limited course content can be accessed by the teacher through the backup/maintenance tool in any course.
It will export documents, links, forums and tests to the Common Cartridge 1.3 format, which generates a zip file named something.imscc (you can explore it as a zip file by just renaming it to .zip).
This .imscc file can then be imported into another compatible Common Cartridge 1.3 system, through their own import process.

# Technical level description

Limited support for Common Cartridge 1.3 has been added in Chamilo 1.11.16 (August 2021), based on the libraries already developed [in Moodle 3.10](https://github.com/moodle/moodle/blob/MOODLE_310_STABLE/backup/cc/).

Due to naming conventions, the classes have been considerably refactored, as Moodle 3 did not respect [PSR-1](https://www.php-fig.org/psr/psr-1/#3-namespace-and-class-names). This might (sadly) make it relatively complex to find the original code in Chamilo's code, but the intent was not to confuse anyone (sorry if it does).

Despite [defining 6 question "profile" types](https://github.com/moodle/moodle/blob/375a1163378f4fd5af36aa633c08c0431c9ad74b/backup/cc/cc_lib/cc_asssesment.php#L51), however ([as the standard specifies](https://www.imsglobal.org/cc/ccv1p3/imscc_Implementation-v1p3.html#toc-56)), this implementation only supported [5 types](https://github.com/moodle/moodle/blob/375a1163378f4fd5af36aa633c08c0431c9ad74b/backup/cc/cc_lib/cc_asssesment.php#L1993) and [we only implemented 2](https://github.com/chamilo/chamilo-lms/blob/03e1960b1d83e4df59f1203cdfaa7380d9104ba4/main/common_cartridge/export/src/lib/assesment/CcAssesmentHelper.php#L120) of those so far (unique answer and multiple answer), the rest being left for another opportunity with specific demand for this. Instead, we focused on supporting documents, forums, links and assets/resources, additionally to the exercises which can already be exported to QTI (another IMS-supported standard).