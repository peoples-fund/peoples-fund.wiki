1. Tord works on civicrm-drupal.ihavearrived.org until Frederik is happy with the front page and one of the static pages (the others can be done in the same way as the static page that we are happy with when we start working on the real site
2. Frederik approves the layout of the front page and one static page (and tells Tord which of the static pages is ok)
3. Tord works on setting up the Drupal system on CiviHosting to be able to add content
4. Tord adds content to the new site (this time with all the static pages)
5. Tord adds links between pages. Important that they are not absolute if we want them to work after the domain name update (see below)
6. Frederik creates a logo (or logos) with high quality (i have the original .ai files but cannot work with them) and Tord adds this to the site
7. Frederik approves the new site
8. Tord asks CiviHosting for the pointing of the peoplesfundglobal.org domain name to be done to the new site.  *After this the old WP site cannot be reached (easily), instead people will arrive at the new site*
9. ~~Tord asks CiviHosting to update the settings file for Drupal so that it works with the new domain name https://www.drupal.org/node/2150059~~
10. Tord updates the CiviCRM settings as well: In civicrm.settings.php:
`define( 'CIVICRM_UF_BASEURL', 'http://42.42.42.42' );`
11. Frederik purchases an ssl certificate for the site https://civihosting.com/sslpurch
12. Tord verifies that everything is working ok
13. Tord installs the Stripe plugin for CiviCRM and sets up the plugin
14. **Tord and Frederik does the setup of the CiviContribute contribution page**
14. Tord tests that fake money can be donated with a test account
15. Tord tests that real money can be donated
16. Everyone is happy! :)

Additional tasks:
* Tord goes through the issue list to see if there are additional things that needs to be done
* Tord checks http/https links
  * Including for the `/www/www/sites/default/civicrm.settings.php` file

