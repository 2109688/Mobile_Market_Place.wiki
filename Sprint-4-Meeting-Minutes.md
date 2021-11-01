# Sprint Planning

_13 October 2021_

**Members present:**

* Shlomo Brill
* Yaakov Brill
* Vusumzi Booi
* Matthew Dacre
* Sithole Tawanda
* Moshe Brill
* Anri Pienaar

**Members missing:**

* Shan O’Neil (minutes writer) [Loadshedding]

We need to have multiple activity and state diagrams for every process in our system (Currently we don't have diagrams for every process in our system).

We had some bugs in our cart page like totals not updating correctly or the total items not being counted correctly, so we need to fix that.

We should add a toast message pop up whenever the user clicks add to cart.

We should track all orders that users place and keep it stored somewhere like a database, as well as have an order tab the user can click on to see their order history.

We also want to be able to download an invoice template for items purchased from a single order.

# Scrum backlog refinement

_13 October 2021_

**Members present:**

* Shlomo Brill
* Yaakov Brill
* Vusumzi Booi
* Matthew Dacre
* Sithole Tawanda
* Moshe Brill
* Anri Pienaar

**Members missing:**

* Shan O’Neil (minutes writer) [Loadshedding]

We moved all the user stories from our backlog into sprint 4 to finish off our app completely for the last sprint.

We moved the order history user story, clickable order history, order history PDF download button and orders added to order history from the backlog to sprint 4.

We also added additional user stories for having a dialogue box pop up whenever the user adds/removes an item from the cart.

# Sprint Review

_04 October 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Matthew Dacre
* Sithole Tawanda

**Members missing:**

* Moshe Brill
* Anri Pienaar (Was there but couldn't attend due to technical difficulties)

For the download PDF user story we can use real store invoices as an example of how it should look when we make our own download PDF button.

For the order history we should add a line between each order (similar to the cart page).

The activity diagram should represent the entire workflow of the system, and if the diagram becomes too cluttered we can split it up into multiple diagrams so it's still easy to read and understand, and we need to work on our activity diagrams so they cover the entire workflow of our project.

Otherwise Rylan (Our Client) is happy with the product and how it's looking so far.

# Sprint Retrospective

_01 November 2021_

**Members present:**

* Shlomo Brill
* Moshe Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Anri Pienaar
* Matthew Dacre
* Sithole Tawanda

**Members missing:**

* Vusumzi Booi

We've become much better and quicker at solving problems and using flutter (since this was everyone's first time using flutter for any sort of project) and that experience has made us able to keep up with the workflow even on weeks where everyone was extremely busy with other projects and other work.

Unfortunately with how much other work we've had to do this week we haven't been able to do much testing and get our testing coverage to 80%. We likely won't be able to get 80% coverage before Sprint 4 closes and will need to finish it off during the week period before the final marking starts.

# Daily Scrums

_18 October 2021_

**Members present:**

* Shlomo Brill
* Moshe Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Anri Pienaar
* Matthew Dacre
* Sithole Tawanda
* Vusumzi Booi

**Members missing:**

* None

We assigned user stories to all the members

* Order history screen: Matthew
* Clickable order history: Matthew
* Order history PDF: Shlomo + Moshe
* Orders added to order history: William + Shan
* Add to cart dialogue: Shlomo + Moshe

Testing: Everyone, especially people who aren't doing any user stories

***

_20 October 2021_

**Members present:**

* Shlomo Brill
* Moshe Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Anri Pienaar
* Matthew Dacre

**Members missing:**

* Sithole Tawanda
* Vusumzi Booi

Had a meeting to discuss our work done so far as well as planned a meeting again for tomorrow (21 October) to go over some testing for people who might still need help with it.

***

_21 October 2021_

**Optional meeting on testing**

Import the 4 imports from another testing file and then in the last import (market_place/widgets/testing.dart) replace the testing.dart with the file name you're testing (so OrderWidget.dart for the OrderWidget tests).

For the testing then, first write the child for the test case and pump it (with the await) and if that passes we can start writing test cases using the expect(find.byType, find thing).

This is a very high level overview of the testing but that's basically all there is to it, you can use other test files as an example for writing your tests and this is just the general process of setting it up.

You create the test files by just right clicking on the file you want to test and clicking on the test button, if there is no file you can just create a file (or it will take you to the test file for the page).

If the https request won't go through you can create a default list that the test instead checks and returns a result on to work around it.

The password input is enclosed in a scaffold, if you get an error about the material widget not being found using a scaffold fixes this problem.

Go onto the github, [click on coveralls](https://coveralls.io/github/2109688/Mobile_Market_Place?branch=main) then you can see on the coveralls which files have test coverage and which don't to see what needs to be worked on.

***

_26 October 2021_

**Members present:**

* Shlomo Brill
* Moshe Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Anri Pienaar
* Matthew Dacre
* Sithole Tawanda
* Vusumzi Booi

**Members missing:**

* None

Need to add an order history database and set it up so we can checkout from the cart and it gets added to the order history.

Software Architecture diagrams aren't 100% correct and need to be fixed.

Need to add to cart dialogue for the user story.

Testing percentage is still really low and we need to try and aim to get it to 80%.

***

_01 November 2021_

**Members present:**

* Shlomo Brill
* Moshe Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Anri Pienaar
* Matthew Dacre
* Sithole Tawanda

**Members missing:**

* Vusumzi Booi

Just talked about the things Rylan mentioned during our review and confirmed that everything that was mentioned was completed/worked on so that we'll be ready for Sprint 4 to end. 

We plan on only needing to do testing for the next week before our "Final marking" since everything else is complete.