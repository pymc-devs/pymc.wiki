**Alert**: If you are a Windows user who downloaded Anaconda or Miniforge in the days between 2022-06-06 to 2022-06-08 by clicking on the links on our Wiki installation page: https://github.com/pymc-devs/pymc/wiki/Installation-Guide-(Windows), your system is likely compromised.

## What happened

On 2022-06-08 we noticed that the Wiki page https://github.com/pymc-devs/pymc/wiki/Installation-Guide-(Windows) has been altered twice, changing the links to the Anaconda and Miniforge installers to suspicious looking domains. Here are the two diffs:

* https://github.com/pymc-devs/pymc/wiki/Installation-Guide-(Windows)/_compare/bd59c1eb7a54633f6418e78047e3c7a0c707c74b...a8ac9584ce38058269d7e23e7c05d44b0241cb3b
* https://github.com/pymc-devs/pymc/wiki/Installation-Guide-%28Windows%29/_compare/b74c076%5E...b74c076

The file behind this link contained Malware: https://www.virustotal.com/gui/file/7c77e5599cd25c702bc000331b9934feb9dc1f8098ac7e3e40301020c1442564/detection

## Response
* We reverted the links to their official sources
* We disabled public write access to our wiki
* We checked the other links in our installation instructions and confirmed that they look correct
* We reported the user https://github.com/Zapelphilipp to GitHub (the other user's account seems to already been deleted)

We'd like to apologize to all users who might have been affected by this.