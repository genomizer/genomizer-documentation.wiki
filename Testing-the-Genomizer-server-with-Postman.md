The [`genomizer-server`](https://github.com/genomizer/genomizer-server/) repo includes a [functional test suite](https://github.com/genomizer/genomizer-server/tree/master/postman-test) for the Genomizer REST API implemented using [Postman](https://www.getpostman.com/), which is a Chrome extension for debugging/testing REST applications. This document describes how to install the Postman extension, run the existing test suite and add new tests.

# Installing Postman

*  Open the Chrome browser (called `chromium` on Linux).
*  Go to https://www.getpostman.com/
*  Click on "Get it now!", which will take you to the Postman page in the Chrome Web Store. Click on "Add to Chrome" and then click on "Confirm": 

![Confirm](http://i.imgur.com/DwE7Bih.png)

*  In Chrome, click on Apps -> Postman to open the Postman application.

![Apps -> Postman](http://i.imgur.com/7vfUzqm.png)

*  Our test suite requires the Jetpacks upgrade to be installed. In the Postman window, click on "Tests" and then on "Try for 14 days".

![](http://i.imgur.com/MGmvnsP.png)

![](http://i.imgur.com/vGMCoBF.png)

*  You're now all set and ready to go.

# Running the existing test suite

*  Ensure that the Genomizer server is running. For the purposes of this tutorial, we'll assume that the Genomizer server is running on `http://localhost:7000`.

* In the Postman window, click on "Manage Environments":

![](http://i.imgur.com/ls9vbgj.png)

* Add a new environment, and set the environment variables `EnvVarServer`, `EnvVarUser` and `EnvVarPassword` to the server address, login and password, as shown on the screenshot:

![New Environment](http://i.imgur.com/xrrkaxl.png) 

* Click on "Collections -> Import into Postman" and import the existing test suite from the `genomizer-server` repo into Postman:

![Import Collection](http://i.imgur.com/Z4IdBYu.png)

* Open the Collection Runner. Choose the Genomizer collection and the environment that you created:

![](http://i.imgur.com/LyI1mLS.png)

* Click on "Start". The result should look similarly to the following:

![Run Collection](http://i.imgur.com/3wRVlub.png)

The one failing test in the picture is due to [issue 302](https://github.com/genomizer/genomizer-server/issues/302).

# Adding new tests

TODO.

# See also

* [Genomizer REST API documentation on Apiary.](http://docs.genomizerexperimental.apiary.io/)
* [Test examples from the Postman documentation](https://www.getpostman.com/docs/jetpacks_examples).