[Azzenda](/MediaYouCanFeel/Azzenda/) uses multiple test scenarios to ensure testing is working properly. Protractor is used for testing the front-end (and general capability) of the application, and is what runs a majority of the test cases.

## Initial Set-up
To ensure the test cases can run successfully, ensure the database is empty. Then, run the [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests). This will create a number of Users and Projects to get some workable data for the other tests to use.

## Other Test Scenarios
The other test scenarios are as follows (unless otherwise noted, these can be run "back-to-back" without having to wipe out the database and re-run the Initial Protractor Tests):

* [Event Test Scenarios](/MediaYouCanFeel/Azzenda/wiki/Event-Test-Scenarios)
 * Creates Events with various configurations (Fixed vs. Range, Required Guests vs. Additional Guests vs. Combination, etc.)