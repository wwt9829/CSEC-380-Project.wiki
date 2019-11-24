- **Provide a link to the test cases you generated for this activity.**

[Travis CI Build #221](https://travis-ci.org/wwt9829/CSEC-380-Project/builds/616189545)

- **How would you fix your code so that this issue is no longer present?**

A simple fix to mitigate the SSRF vulnerability would be to perform additional checks on the file obtained
via URL in order to ensure that the file is a .mp4 file and not an arbitrary command. 


- **How does your test demonstrate SSRF as opposed to just accessing any old endpoint.**



