# Test record

Test              | Result | Browser/OS         | Tester | Notes
----------------- | ------ | -----------        | ------ | -----
tc static pages   | OK     | CD56/Lu16          | Tord   |
tc static pages   | OK     | CA55/Andr4         | Tord   |
tc js page        | OK     | CD56/Lu16          | Tord   |
tc js page        | OK     | OD43/MacOS10.10.5  | Fred   |
tc js page        | OK     | FD43/MacOS10.10.5  | Fred   |
tc static pages   | OK     | OD43/MacOS10.10.5  | Fred   |
tc static pages   | OK     | FD43/MacOS10.10.5  | Fred   |
tc static pages   | OK     | SI/iOS10.2.1       | Fred   |
tc js pages       | OK     | SI/iOS10.2.1       | Fred   |
tc static pages   | OK     | OI/iOS10.2.1       | Fred   |
tc js pages       | OK     | OI/iOS10.2.1       | Fred   |
tc informal performance | OK | -             | Various | Several people in different counties have run the tests and all say that the performance is equal or better than other sites

*Please add the results of new test runs to the end of the list*

You can find the test cases [here](https://github.com/peoples-fund/peoples-fund/tree/master/docs/manual-testing)

Legend:
* Browsers:
  * CD: Chrome Desktop
  * CA: Chrome on Android
  * FD: Firefox Desktop
  * OD: Opera Desktop
  * OI: Opera on iOS
  * SI: Safari on iOS
* Operating systems:
  * Lu: Lubuntu
  * Andr: Android
  * Win: Windows
  * Mac: MacOS
  * iOS: iOS

We have left these out from the table but may add them later on:
* Date
* Test protocol


# Tools

* https://www.equafy.com/ - Cross-OS, requires Firefox
* http://netrenderer.com/ - Multi-platform
* http://browsershots.org/ - Multi-platform
* http://spoon.net/browsers/ - For Windows


# Tests

General strategy:

* Different clients:
  * Browsers
  * Mobile or desktop
* Pages:
  * Front page
  * Static pages
  * membership JS page
  * CiviCRM pages (membership)
  * CiviCRM pages (internal)
* Other:
  * Menu system navigation
  * Performance
    * For people outside Europe and North America
  * ~~Load~~
  * Backup and restore
  * *Security*

## Membership 1 - JS

## Membership 2 - ____

## Browser compat

Run these tests with different browsers:
* _____
* _____
* _____

***Each test should be run on at least one desktop browser and at least one mobile browser***

## 

