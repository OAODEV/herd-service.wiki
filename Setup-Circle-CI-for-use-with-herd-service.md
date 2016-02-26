# Create a circle.yml file for your repo

circle.yml is a simple YAML file where you make any configurations necessary for your web app/service. You place the file in your git repo's root directory and CircleCI reads the file each time it runs a build.

For a full explanation, please review [this document](https://docs.google.com/a/adops.com/document/d/1ArFoBFocOskUO7x6ylNSQE2U331ffoqKH4-WXd3ZW38/edit?usp=sharing).

# Add your project to Circle CI

Go to [https://circleci.com/add-projects](https://circleci.com/add-projects) and follow the instructions to choose which GitHub project to watch. Expect CCI builds to fail until all procedures outlined in this document are implemented.

# Environmental Variables

Since your circle.yml file lives in the git repo, you will want to enter all sensitive/secret values as environmental variables in the CCI UI so they are not exposed on GitHub,etc. 

On the Project Settings page for your repo, click Tweaks > Environmental Variables in the left hand sidebar. Enter the names and values for the following.

<table>
  <tr>
    <td>Name</td>
    <td>Location of value</td>
  </tr>
  <tr>
    <td>ci_token</td>
    <td>"CI token for herd service" entry in adops.1password.com Technology Vault.</td>
  </tr>
  <tr>
    <td>gcloud_email</td>
    <td>
“gcloud credentials “secure note in adops.1password.com Technology Vault.</td>
  </tr>
  <tr>
    <td>gcloud_key</td>
    <td></td>
  </tr>
</table>


If you need to create new values for the above (thereby invalidating any existing ones - s):

* First generate a new JSON key in the [Developer Console](https://console.developers.google.com/):

    * Select API Manager from the Gallery (hamburger to the left of "Google Developers Console")

    * Select Credentials

    * Select (or create) your service account.

    * Click "Generate new JSON key"

* Base64 encode the JSON file

    * cat <keyfile.json> | base64

* Set `gcloud_key` the resulting block of base64 encoded text.

* Set `gcloud_email` to [`account-2@$gcloud_project_id.iam.gserviceaccount.com](mailto:`account-2@lexical-cider-93918.iam.gserviceaccount.com)`
