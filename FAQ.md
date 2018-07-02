# General FAQ

* [I am having trouble running the samples, what can I do to debug them?](#debugsamples)
* [I receive an error similar to the following, "`Error: unable to locate service for request (-2147483647)`", when attempting to invoke the File Transfer DXL service](#noservice)

# General

**Q:** <a name="debugsamples">I am having trouble running the samples, what can I do to debug them?</a>

>**A:** The following steps are generally useful for debugging the samples:
>  * Ensure the [prerequisites for the File Transfer DXL client](Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```

**Q:** <a name="noservice">I receive an error similar to the following, "`Error: unable to locate service for request (-2147483647)`", when attempting to invoke the File Transfer DXL service</a>

>**A:** This typically occurs if the [File Transfer DXL Service](https://github.com/opendxl-community/opendxl-file-transfer-service-python) is not running.
