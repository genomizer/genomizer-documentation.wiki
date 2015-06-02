The [`genomizer-server`](https://github.com/genomizer/genomizer-server/) repo includes a [functional](http://en.wikipedia.org/wiki/Functional_testing) [test suite](https://github.com/genomizer/genomizer-server/tree/master/postman-test) for the Genomizer REST API implemented using [Postman](https://www.getpostman.com/), which is a Chrome extension for debugging/testing REST applications. This document describes how to install the Postman extension, run the existing test suite and add new tests.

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

The one failing test in the screenshot is due to [issue 302](https://github.com/genomizer/genomizer-server/issues/302).

# Adding new tests

Adding new test cases is fairly easy. Let's add a test for the annotations API.

If you are currently editing a request, save it and click on "Reset". Enter `{{EnvVarServer}}/annotation` in the address field, click on "Headers" and add a new header `Authorization` with the value `{{EnvVarToken}}`. That's all! Now click on "Send". The result should look approximately like the following:

![GET Request](http://i.imgur.com/0sqzuMG.png)

Now let's add some JavaScript tests for this request. Click on the "Tests" button and paste in the following snippet:

```
var data = JSON.parse(responseBody)

var developmentStage = {"name":"Development_Stage","values":["freetext"],"forced":false}
var tissue = {"name":"Tissue","values":["freetext"],"forced":true}
var species = {"name":"Species","values":["","Human","Fly","Rat"],"forced":true}
var sex = {"name":"Sex","values":["","Female","Male","Unknown","Does_not_matter"],"forced":false}

tests["Contains development stage"] = $.inArray(developmentStage, data)
tests["Contains tissue"] = $.inArray(developmentStage, data)
tests["Contains species"] = $.inArray(developmentStage, data)
tests["Contains sex"] = $.inArray(developmentStage, data)
```

This code parses the response JSON and checks that certain objects are present in the response. The [`$.inArray`](https://api.jquery.com/jQuery.inArray/) function comes from JQuery; the full list of JS libraries that can be used from inside Postman is available [here](https://www.getpostman.com/docs/jetpacks_sandbox).

Now, if you click on "Send" you will see the following response:

![Test Response](http://i.imgur.com/bkjhwNd.png)

Click on "Add to collection" to add the test case to the Genomizer collection:

![Add to collection](http://i.imgur.com/r950VZ4.png)

To save the collection, click on "Share Collection -> Download as File" and update the [`postman-test/Genomizer.json.postman_collection`](https://github.com/genomizer/genomizer-server/blob/develop/postman-test/Genomizer.json.postman_collection) file in the repo.

![Great success!](http://i.imgur.com/Z12nri5.jpg)

Check out the [Postman documentation](https://www.getpostman.com/docs/jetpacks_writing_tests) if you have any remaining questions. You can also look at existing test cases for inspiration.

# See also

* [Genomizer REST API documentation on Apiary.](http://docs.genomizerexperimental.apiary.io/)
* [Test examples from the Postman documentation](https://www.getpostman.com/docs/jetpacks_examples).