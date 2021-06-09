## The CIIP Dashboard

The Dashboard is a central overview page with navigation to all features needed to manage the CIIP web application. Note that some features available only to administrators are not visible in the analyst dashboard.

<div align="center">
  <img width="800" alt="Administrator Dashboard" src="https://user-images.githubusercontent.com/5522075/120377288-cb517a00-c2d1-11eb-988f-918f020df27b.png">
</div>

### Program Administration

[Review applications](./Guide-to-Application-Review-for-CIIP-Analysts), access [data insights](#data-insights), and manage program-specific settings like products, benchmarks and reporting periods.

### Reporting Operations

Create, search and manage access requests, operations and facilities.

#### Access Requests

Here you can manage users' access to apply for CIIP (or view and edit applications) on behalf of an industrial operation.

Next to each request is the option to **Approve** or **Reject** the request. An access approval or rejection may be reversed at any time by clicking **Reset**. Users receive email notification when their access request has been approved; however they do not receive notification of rejection, or if their access has been reset.

#### Operations and Facilities

Add a new facility or operation by searching for an existing one or adding a new one. Note, however, that manually adding an operation or facility via these pages has the potential to create duplicate and SWRS-orphaned operations and facilities in the data.

### Form Configuration

In this section you can edit the form options available to applicants regarding NAICS codes, allowed products and mandatory products. More information on this is listed in the subsection, [NAICS and Product Configuration](./NAICS-and-Product-Configuration)

### Users List

You can view all users' information here including their name, occupation, and contact details.

Granting or revoking access to an IDIR user must be done in the [Single Sign-On (SSO) administration console](https://oidc.gov.bc.ca/auth/admin/pisrwwhx/console/index.html), aka. Keycloak, by someone who has been granted the Keycloak "Realm administrator" privilege. This privilege is separate from the CIIP administrator privilege.

### Program Administration

### Submitted Applications

The list of submitted applications can be navigated by filtering and sorting by attributes like ID, operator, facility name, reporting year, date and status.

The application review page allows analysts to review, comment, and make a decision or request changes to a submitted application. Review progress and internal commenting facilitates collaborative team review of applications, and automated validation checks proactively direct reviewers' attention to potential items of concern. [Learn more about application review](./Guide-to-Application-Review-for-CIIP-Analysts).

#### Data Insights

The business intelligence tool [Metabase](https://www.metabase.com/) is available to internal BC Government users, providing decision support to answer data-driven questions such as, for example, which industrial products confer the highest emissions of a certain type. Clicking this link will take you to an external but secure site to access [CAS' managed instance of Metabase](https://cas-metabase.nrs.gov.bc.ca). Get started with the Metabase user guide [available here](https://www.metabase.com/docs/latest/users-guide/start.html).

![metabase-example](images/metabase-example.png)

#### Products and Benchmarks

View, create and edit each product that facilities can report for the current reporting period. Clicking the Settings icon enables viewing and editing the product details and benchmarks.

Greenhouse gas (GHG) emissions benchmarks include items such as the associated reporting years, eligibility thresholds and the incentive multipliers needed to make accurate calculations. In the products table, the benchmarks are accessible via the Settings icon as pictured.

![product-link-benchmark-editing](https://user-images.githubusercontent.com/18739261/116159373-f8908400-a6a4-11eb-9fbd-a81b80fadd5d.jpg)

Note this page is also accessible via the **Manage Products** link shown on the [Allowed & Mandatory Products](https://github.com/bcgov/cas-ciip-portal/wiki/NAICS-and-Product-Configuration) page.

#### Reporting Periods

Administrators can create a new reporting period, view past reporting periods, and edit the dates for the currently open reporting period here.
