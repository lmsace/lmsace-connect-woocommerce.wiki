
LMSACE Connect
==================

**LMSACE Connect** is a woocommerce integration plugin that focused on the Moodle + WooCommerce Integrations.

It gives the course creatores as options to import courses from the Moodle LMS and create courses as woocommerce products and sell their courses to customer.

Once the course products are purchased by customer, Plugin will create those users on Moodle LMS and enrol them into the linked course.


### Version

Plugin version: 1.0

Released on: 28 March 2022

Authors: https://lmsace.com, LMSACE Dev Team

### Plugin Repository

#### Wordpress Side Plugin.
[https://github.com/lmsace/lmsace-connect](https://github.com/lmsace/lmsace-connect-woocommerce)

#### Moodle Side Plugin.
Helps to genearate the token easier.
[https://github.com/lmsace/lmsace-connect-moodle](https://github.com/lmsace/lmsace-connect-moodle)

#### Moodle Side Auth plugin.
Helps to perform the SSO between Moodle and WooCommerce.
[https://github.com/lmsace/lmsace-connect-auth](https://github.com/lmsace/lmsace-connect-auth)


## Dependencies

Component: WooCommerce

Version: 3+

Plugin URI: https://woocommerce.com/


## Documenation

The official documentation for LMSACE Connect can be found at [README.MD](https://github.com/lmsace/lmsace-connect-woocommerce/blob/main/README.md).


## Bugs and Problems Report.

This plugin is carefully developed and highly tested with multiple version of Moodle LMS, WordPress, and WooCommerce. If you found any issues with LMSACE Connect or you have any problems or difficulty with its workflow please feel free to report on Github: https://github.com/lmsace/lmsace-connect-woocommerce/issues. We will do our best to solve the problems.


## Feature Proposals.

You are develop custom feature for LMSACE Connect. Please create pull request and create issue on Github: https://github.com/lmsace/lmsace-connect-woocommerce/issues.


## Features.

1. Selective Course Imports.
2. Link course with existing products.
3. User creation and enrolment on order completion.
3. User unerollment on order cancellation.
4. Selectable role for pariticipants.
5. Single Sign ON.
6. Include course summary and structure.


### Installation steps using ZIP file.

> **Note:** Make sure the **Woocommerce** is correctly installed.

1. Clone Project Git repository in any of your prefered location.

2. Rename the folder name into '**lmsace-connect**'.

3. Next login as Site administrator

4. Go to '*Plugins*' -> '*Add New*' -> '*Upload Plugin*', On here upload the plugin zip '**lmsace-connect.zip**'.

5. Click the "**Instal Now**" button.


> You will get **success message** once the plugin installed successfully.


6. By clicking "**Activate**" button on success page , Plugin will activated and you will redirect to Your dashboard.


### Installation steps using Git.


1. Clone **LMSACE Connect** plugin Git repository into the folder '*plugins*'.

> '*Your root diroctory*' -> '*wp-content*' -> '*plugins*'.

2. Rename the folder name into '**lmsace-connect**'.

3. Next login as Site administrator

4. Go to the '*Plugins*' -> '*Installed plugins*'. On here LMSACE Connect plugin will listed.

5. Activate the plugin by clicking "**Activate**" button placed on the bottom of the plugin name, Plugin will get the success message.


## Steps to setup connection.

> Please install the moodle side plugin and generate webservice token in your Moodle LMS.<br> Follow the steps mentioned on the readme to generate token. [https://github.com/lmsace/lmsace-connect-moodle](https://github.com/lmsace/lmsace-connect-moodle)

1. Log in as site administrator and go to admin backend.

2. Go to the **LMSACE Connect**.

3. Enter your Moodle Site URL and Site token which you can copy from your Moodle **LMSACE Connect** "*General*" tab.

> Note: Test the given details are working fine using the "**Test Connection**" button.

4. Please click the '**Save Change**' button to save the details.

![Connection Setup](https://www.lmsace.com/docs/lmsace-connect/images/connection-setup.png)

> After you have saved the details, you can get the notification about the connection status. If you received any errors then please check the given details.

5. Once you completed the connection setup successfully. Please goto the "**General Setup**" tab.

6. In General setup, Please select the role for a customer user. The selected role will be assigned for the pariticipants who enrolled in the course from your WooCommerce.

![Connection Setup](https://www.lmsace.com/docs/lmsace-connect/images/general-setup.png)


## Steps to setup Single Sign ON

> Please install the Moodle sofware auth plugin and enable the auth plugin.<br> Get the source from github repo. [https://github.com/lmsace/lmsace-connect-moodleauth](https://github.com/lmsace/lmsace-connect-moodleauth)

After the installation of the LMSACE Connect SSO plugin, it needs to be enabled in the Moodle LMS. Here's how you can enable SSO using the LMSACE Connect SSO authentication plugin:

1. Go to '*Site Administration*' -> '*Plugins*' -> '*Authentication*' -> '*Manage authentication*'.
2. In the "*Available authentication plugins*" table, find the plugin "**LMSACE Connect SSO**" and click the Eye icon to enable SSO.


## Import courses as products.


> **LMSACE Connect** brings the course import as much easier compare with other moodle + woocommerce integrations options.

1. Goto the "**Import courses**" tab in "**LMSACE Connect**" admin menu.

2. In Import page, you can view the list of courses available in the connected Moodle LMS instance.

3. Click the checkbox to select the courses you want to import.

4. Select any or all options based on your need. After the course table, You can found the various "***Import Options***".

5. Click the "**Start Import Courses**" button to import the selected courses.

> **LMSACE Connect** will import the courses in background using WP_Schedule if you have tried to import more than 25 courses in single time.

![Import Courses](https://www.lmsace.com/docs/lmsace-connect/images/import-course.png)


### Import features

LMSACE Connect offers several options for importing courses. These options provide flexibility in how you import and handle course data. Here are the available options:

1. **Import Selected Courses as WooCommerce Product**:

     - This option allows you to import selected courses and create WooCommerce products for them. This can be useful if you want to sell your courses as products on your WooCommerce store.

2. **Import Selected Courses as Product and Save as Draft**:

     - With this option, you can import selected courses as products in LMSACE Connect, but they will be saved as drafts initially. This gives you the opportunity to review and make any necessary adjustments before publishing them.

3. **Update Existing Linked Product Data with Current Course Content**:

     - If you have already imported courses as products in LMSACE Connect, this option enables you to update the existing product data with the latest course content. It helps you keep the product information synchronized with any changes made to the course content.

4. **Import Selected Courses with Their Category**:

     - This option allows you to import selected courses along with their respective categories. It ensures that the course categorization is maintained during the import process.

5. **Import Selected Courses with Their Details Summary**:

     - By choosing this option, you can import selected courses while also including a detailed summary of the course. This can provide users with a quick overview of the course content and help them make informed decisions.


## Additional options to enhance SSO

#### SSO Activation Method
 
LMSACE Connect provides two options for the SSO Activation Method, allowing you to define when the Single Sign-On (SSO) functionality is triggered.
 * **Login on WP**: With this option, SSO will be activated when a user logs into WordPress. Once authenticated, the user can seamlessly access other connected systems or applications without the need for additional logins.
 * **Access the Course**: Selecting this option triggers SSO when a user accesses a specific course from the "My Courses" page in WooCommerce MyAccount section.

#### Redirectless SSO
  * The Redirectless Single Sign-On (SSO) feature creates a seamless background session in Moodle LMS when a user logs into WordPress. This allows users to access Moodle resources without being redirected to another login page. Please note that **Redirectless SSO only works when the "SSO Activation Method"** setting is set to "Login on WP."

#### Create users in Moodle on new registration**
  * The "Create users in Moodle on new registration" setting in LMSACE Connect determines when users are added to Moodle LMS. If enabled, users will be created in Moodle right after they register on the WooCommerce. However, if this setting is disabled, user creation in Moodle will occur when they try to log in or access Moodle through WooCommerce.

#### Authentication Type

  LMSACE Connect provides two options for how users authenticate and log in to the system: Manual and LMSACE Connect.
   1. **Manual Authentication**:

		- The Manual method allows users to log in to Moodle via WordPress and automatically creates a Moodle user with a new password. The user\'s password is then sent to them via email, enabling them to log in to Moodle directly using the shared credentials. Also it allows users to login via SSO.

   2. **LMSACE Connect Authentication**:

		- The LMSACE Connect method offers SSO integration with Moodle LMS using the auth_lmsace_connect authentication method. With this method, LMSACE Connect creates a new user without a password in Moodle. Users can only access the Moodle site using SSO, and direct login into Moodle is disabled.


## Copyright

LMSACE DEV TEAM https://lmsace.com

### Review

You feel LMSACE Connect helps you to sell courses easier. **Give a review and rating on wordpress.org**, it means lot for us. We are looking for your comments.

