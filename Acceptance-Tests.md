# Introduction
Generally speaking, acceptance tests can be performed in three types of tests: **White Box Testing**, **Black Box Testing**, and **Grey Box Testing**. 

We selected our housemates and friends to perform the test, as they could all be considered potential users of our project. We executed each test as documented below. Due to the time constraint, we designed the content to be covered in the next test according to the feedback from the previous test.

## White Box Testing

Since we started acceptance tests a little bit late and our user has no coding-related knowledge, we decided to skip this test and focus more on black box testing and grey box testing.

## Black Box Testing

We designed separate test scenarios based on the two modes provided by the webpage: customer mode and manager mode:

### Customer Mode

Based on the structure of the system we designed, we asked users to follow the following steps to test it: register an account -> log in -> enter the customer mode -> browse a few brands at random -> choose ski equipment to rent from the brands that still contain rentable equipment.

Every step went smoothly, the program did not crash, and there was no confusion among users about the messages that appeared on the screen. However, we noticed that when renting Black Crows brand equipment, the program only returns the message *"No Black_Crows available right now, please choose other brands or contact with the manager"* to the user.

(The following picture is showing the warning message that is presented correctly after we found the problem and fixed it.)

![warning message](https://github.com/ITworkonline/ski_rental_heroku/blob/main/pics/warning.png "The warning message that was presented correctly after we found and fixed the problem.")

This is normal for users, because it just means that the brand does not have equipment that can be rented at the moment. However, we as programmer for this project know that we have created some Black Crows equipment that are available for rent during the pre-test, not to mention the warning message itself is displaying the brand name as **"Black_Crows"** instead of **"Black Crows"**.

### Manager Mode

## Grey Box Testing

