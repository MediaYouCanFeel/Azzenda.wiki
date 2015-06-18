[Azzenda](/MediaYouCanFeel/Azzenda/) uses multiple test scenarios to ensure testing is working properly. Protractor is used for testing the front-end (and general capability) of the application, and is what runs a majority of the test cases.

## Initial Set-up
### Installing Protractor
Install Protractor by running the following command from the "application" folder:

`npm install -g protractor`

From the same location, install the webdriver-manager:

`webdriver-manager update`

Then start the webdriver-manager:

`webdriver-manager start`

You can check to make sure the webdriver-manager is running by going to [http://localhost:4444/wd/hub](http://localhost:4444/wd/hub).

### Run Initial Tests
To ensure the test cases can run successfully, ensure the database is empty. Then, run the [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests). This will create a number of Users and Projects to get some workable data for the other tests to use.

## Other Test Scenarios
The other test scenarios are as follows (unless otherwise noted, these can be run "back-to-back" without having to wipe out the database and re-run the Initial Protractor Tests):

* [Event Test Scenarios](/MediaYouCanFeel/Azzenda/wiki/Event-Test-Scenarios)
 * Creates Events with various configurations (Fixed vs. Range, Required Guests vs. Additional Guests vs. Combination, etc.)