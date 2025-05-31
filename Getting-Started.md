# Table of Contents

1. [What you will learn](#what-you-will-learn)
2. [Create a new project](#create-a-new-project)
3. [Installing maple library](#installing-maple-library)
4. [Writing your first test case](#writing-your-first-test-case)
5. [Executing the test](#executing-the-test)

# What you will learn

- How to start a new testing project with maple.
- How to configure the environment to test your private or public speckle projects.
- How to run write specification functions (specs) to check your model.
- How to use the general maple commands `(get, where, its, should)`.
And finally:
- How to run your specs and get the results!


## Create a new project

First, install python if you haven't already: [https://www.python.org/downloads/](https://www.python.org/downloads/)

Next, create a new empty folder for your project and open it in your Text Editor/IDE.


## Installing Maple library


Its a good practice to have a virtual environment for each python project. You can start a new
virtual environment by running the following command in a terminal:

```sh
python -m venv venv

```

Then, activate the virtual environment just created:

Windows:
```ps
./venv/Scripts/Activate

```
MacOS/Linux:
```sh
source ./venv/bin/activate
```

Now Maple can be installed on the virtual environment using `pip`. On a terminal run:

```sh
pip install maple-spec
```

## Writing your first test case

Create a file called `specs.py` on the root of your Project Folder.
Copy the following text into it:

```py
# specs.py

import maple as mp

def test_check_door_height():
    mp.it("Checks that the door height its at least 2.0 m")

    mp.get("type", "IFCDOOR").its("OverallHeight").should("be.greater", 2.0)

```

### Explanation:

This function checks if the Height of the doors in the models is greater than the expected value. 

On plan english, this specification translates roughly to:

> _Get all the doors. Each door's OverallHeight parameter should be greater than 2.0_

First, we defined a specification by using `mp.it('Explain here what you're testing'). This is useful
when we print the results and to make clear what is the scope of this spec.

> What are **get**, **its** and **should**?

`get()` is used to collect the elements of the model by specifying a filter. On this case, we want all the
elements where their `type` property is equal to `IFCDOOR`.
`its()` selects a property from the Elements that `get` collects to assert.
`should` Specificies that the property should obey a rule. On this case the rule is it should be greater than a value.


## Executing the test

Add this lines bellow your function `test_check_door_height()`

```py
# The next line specifies on which project the test will run
# These are the project and model id of a public project in Speckle
# You can see it on https://latest.speckle.systems/projects/62bd771c0e/models/28e03dc3c7
mp.init_model(project_id="62bd771c0e", model_id="28e03dc3c7")

# This line tells python to run the spec function and print the results
mp.run(test_check_door_height)
```

At the end your spec file should look like this:

```py
# specs.py

import maple as mp

def test_check_door_height():
    mp.it("Checks that the door height its at least 2.0 m")

    mp.get("type", "IFCDOOR").its("OverallHeight").should("be.greater", 2.0)


mp.init_model(project_id="62bd771c0e", model_id="28e03dc3c7")

mp.run(test_check_door_height)

```

Finally, on your terminal run the following:
```sh
python specs.py
```

You should see the output printed on the terminal with the results of the test!

```
============================= Test session =============================
Maple - 0.0.7
collected 1 specs

INFO: -------------------------------------------------------
INFO: Running test: Checks that the door height its at least 2.0 m
INFO: Getting type IFCDOOR
INFO: Getting object from speckle
INFO: Got 14 IFCDOOR
INFO: Selecting OverallHeight
INFO: Asserting - should: be.greater 2.0
============================= Test results =============================

| Checks that the door height its at least 2.0 m               | Passed |

```

Congratulations! You wrote and run your first maple test specification. Next, more advanced
features of maple.
