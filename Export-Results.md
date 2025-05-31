# How to export results

Maple library can export the results using `mp.generate_report()` method. To generate the reports, call the method after `mp.run()` and run your file locally:

### Example
```py
def main():
    mp.init_model(project_id="62bd771c0e", model_id="28e03dc3c7")
    mp.set_logging(True)
    mp.run(test_check_door_height)
    mp.generate_report(output_path=".")

```

### Parameters

The parameter `output_path` expects a path like string. For example passing `"."` will export in the current directory.

Note that the method will not create a directory, so passing a path to a directory that doesn't exist will raise an error.

### Output

The result HTML has a summary table and then a section that shows each spec and how many elements have passed or failed the test.
![image](https://github.com/user-attachments/assets/17c1b248-b5e5-482d-a278-2ad01083995d)
_Summary_

![image](https://github.com/user-attachments/assets/c62a187c-39bf-4116-8d3b-70530cd25e8c)


