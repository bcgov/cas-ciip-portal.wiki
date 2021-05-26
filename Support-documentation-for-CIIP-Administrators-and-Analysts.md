### The CIIP Dashboard

The Dashboard is a central overview page giving access to all the main tools the business will need to manage their application details. (Note: Depending on your permission level, some of the tools may or may not be visible.)

<img alt="Administrator Dashboard" src="https://user-images.githubusercontent.com/18739261/116160261-9173cf00-a6a6-11eb-8322-5693a07e517b.jpg" width=650/>

#### Program Administration

Review applications, access [data insights](#data-insights), and manage program-specific settings like products, benchmarks and reporting periods.

##### Reporting Operations

Create, search and manage access requests, operators and facilities.

The GHG Regulator can add a new facility or organisation here by searching for an existing one or adding a new one. Note, however, that manually adding an organisation or facility via these pages has the potential to create duplicate and SWRS-orphaned organisations and facilities in the data.

#### Form Configuration

In this section you can edit the available options on the forms regarding NAICS codes, allowed products and mandatory products. 

#### User Management

You can view all user information here including their name, occupation, and contact details.

To grant or revoke access to an IDIR user, a Keycloak Realm administrator must first log in to the Keycloak administration console to make those adjustments.

#### Application Review and Comments

The Summary page gives an Admin or Analyst an opportunity to comment, approve/reject an application. By clicking on the 'Open application review' box, the sidebar will open up allowing space for adding and reviewing comments, as illustrated below.

![review-a-comment](https://user-images.githubusercontent.com/18739261/116157497-efea7e80-a6a1-11eb-80df-d2412557f53f.jpg)

As indicated, General comments will be visible to the applicant to address or reply to their comments. Internal comments will only be available to an Admins or Analysts involved in the application.

#### Reporting a Problem

![report-a-problem](https://user-images.githubusercontent.com/18739261/116158209-1a890700-a6a3-11eb-8f3f-a305aa83945b.jpg)

At the bottom right of each screen, there is a pop-out menu for either reporting a problem to the development team by emailing GGIRCS@gov.bc.ca or where you can consult documentation for using the application.

#### Program and Data Management

##### Data Insights

A visual data table of metrics provided by [Metabase](https://www.metabase.com/) is available to internal BC Government users, which can allow for easy access to see, for example, which products are emitting the highest emissions of a certain type. Clicking this link will take you to an external but secure site to access the BC Government's managed instance of Metabase.

![metabase-example](images/metabase-example.png)

##### Product Details

Access, create and edit each product for your facilities from this area. On the product table, clicking the dial icon under the Settings column gives access for viewing and editing products (plus other actions listed below).

![product-link-benchmark-editing](https://user-images.githubusercontent.com/18739261/116159373-f8908400-a6a4-11eb-9fbd-a81b80fadd5d.jpg)

##### Benchmarks

Greenhouse gas (GHG) emissions benchmarks include items such as the start end end reporting years, eligibility thresholds and the incentive multipliers needed to calculate emissions accurately. On the product table, the benchmarks are accessible via the dial icon under the Settings column as shown above. 

##### Linked Products

The use of a product may invariably involve the use of another product. In order to report on the emissions of these, it is advisable to link them to ensure related items are fully accountable. Further instructions for how to create or edit these associations are displayed on the pop-up page 'Product Associations', found by clicking the link as illustrated above.

##### Reporting Periods

This list is a reference for past and future (up to two years) reporting periods and may be editable depending on your role and permissions.

### The Application Review Page

This page summarizes the application to date, listing the four respective sections, Administrative Data, Emission, Fuel, and Production data, along with any comments added for Administrative review. When the details have been reviewed to satisfaction, it's advisable to mark this stage as complete. 

Next, click on 'Open Technical Review' to see any comments left by the Operation Representative and add additional comments as needed for them to review with an option for internal viewing only. Finally, mark the final checkbox, 'Make a decision or request changes' to set the status of the application. 

<img alt="Administrator Review page" src="https://user-images.githubusercontent.com/18739261/118702076-51959880-b7c9-11eb-9ba0-508c11bd5a22.png" width=650/>