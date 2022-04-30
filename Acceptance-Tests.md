# Introduction
Generally speaking, acceptance tests can be performed in three types of tests: **White Box Testing**, **Black Box Testing**, and **Grey Box Testing**. 

We selected our housemates and friends to perform the test, as they could all be considered potential users of our project. We executed each test as documented below. Due to the time constraint, we designed the content to be covered in the next test according to the feedback from the previous test.

## White Box Testing

Since we started acceptance tests a little bit late and our user has no coding-related knowledge, we decided to skip this test and focus more on black box testing and grey box testing.

## Black Box Testing

We designed separate test scenarios based on the two modes provided by the webpage: customer mode and manager mode (the system we used for this test was the one that has been hosted on Heroku so the user cannot see any code for it).

### Customer Mode

Based on the structure of the system we designed, we asked users to follow the following steps to test it: 

1. Register an account
2. Log in
3. Enter the Customer Mode
4. Browse a few brands at random
5. Choose ski equipment to rent from the brands that still contain rentable equipment
6. Logout
7. Enter the URL that links to one of the rental pages to check if the user can actually rent equipment even without an account (which should not happen at all)

Every step went smoothly, the program did not crash, and there was no confusion among users about the messages that appeared on the screen. However, we noticed that when renting Black Crows brand equipment, the program only returns the message *"No Black_Crows available right now, please choose other brands or contact with the manager"* to the user.

![warning message](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/warning_message.png "The warning message that was presented")

This is normal for users, because it just means that the brand does not have equipment that can be rented at the moment. However, we as programmer for this project know that we have created some Black Crows equipment that are available for rent during the pre-test, not to mention the warning message itself is displaying the brand name as **"Black_Crows"** instead of **"Black Crows"**.

Apart from this problem, which has not been and will not be noticed, the errors pointed out by users (at least one of the users calls them "errors") can be roughly summarized as follows:

- This system lacks an API to access PayPal or other financial services to make the rental checkout page more formal.
- This system lacks a page that allows users to change their password and email address for a second time.

We did not accept these proposals. For the second point, we didn't add pages because we had already proven that the system had a database that could record data properly, and that was enough. For the first point, we didn't add an API because we didn't have the extra time to access another API and design an interface and operating logic for it, let alone actually have the system ask for real money from users.

For this test, we summarize the actual issues that need to be modified as follows:

- The database for storing ski equipment cannot find equipment manufactured by Black Crows that can be rented to users.

- The incorrect display of the warning message seems to prove that the page associated with Black Crows is not displayed correctly and that the spacing character is incorrectly replaced with an underscore sign.

### Manager Mode

Based on the structure of the system we designed, we asked users to follow the following steps to test it: 

1. Log in using the previously registered account
2. Enter the Manager Mode with provided password
3. Enter Statis page to check the total income of the specific ski brand
4. Enter Modify page to view and database that records all the ski equipment, whether they are rented or not
5. Add a new equipment
6. Go back to Customer Mode and check if that new equipment is rentable
7. Rent that equipment
8. Go back to Manager Mode and check if the database has been updated
9. Edit the same equipment's status to rentable
10. Go back to Customer Mode and check if that equipment is now back on list
11. Logout
12. Enter the URL that links to the Manager Mode to check if the user can actually access Manager Mode without having an account or the extra code (which should not happen at all)

This time, even though the system didn't crash at any point, users pointed out problems they hadn't found in previous tests of Customer Mode, summarized as follows:

- Equipment produced by Black Crows can be added and modified into the database, but they cannot be found in Customer Mode in any case.

Fortunately, this is the only error found by users in Manager Mode's tests. Therefore, we designed the next test specifically for this scenario.

## Grey Box Testing

We designed the following process based on the information collected in the black box tests. This time, we asked the user to run a system that was hosted locally so that the user could have a bit of insight into the architecture of the system even though they don't have any coding-related knowledge.

### Spacing-Related Issue

1. Open PyCharm and load the project
2. Enter `python run.py` in the terminal
3. Click on the link appeared on the terminal window
4. Enter the Customer Mode
5. Click on Black Crows icon to view its rentable equipment
6. Go back to PyCharm and check the route at this step

We found that the system was trying to direct to the following path:

![path](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/path.png "The current path in the system.")

We asked the user to go to the customer.html file in the project and noticed the following code:

```
<a href=/customer/Black_Crows>
                <button class="btn btn-secondary" style="height:50px;width:100px;margin:15px">
                Black Crows</button>
</a>
```

We did some research and found that the way for asking the page to read a spacing is not by using `_` but by using `%20`. We replaced `_` by `%20` and ran the test again. Now the system can read the data relates to Black Crows properly and display its corresponding records:

![balck crows](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/page.png "The page that is working in the right way.")

We quickly found out all the spacing-related issues, fixed them and pushed the [commit](https://github.com/ITworkonline/ski_rental_heroku/commit/e0ef65aa9f9e6f20ca6aa8dd9533fe93337a266d) to the main branch:

![fixed](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/fix.png "The commit that contains this fix.")

## Conclusion

Through this series of tests, we only managed to find and correct one bug (though it was fatal enough to make it impossible for users to access equipment produced by Black Crows anyway), but it gave us hands-on experience with acceptance tests that we can carry over into various future program developments.