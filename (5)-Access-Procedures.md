## Accessing the data

We create symbolic links to the Medicare data within the “/raw/” folders. From the command line, you can set up new symbolic links within the “/raw/” folder using the following command: “ln -s source_file link_name”, where source_file is the file path for the raw Medicare data and link_name is the name of the symbolic link. These symbolic links should be created as needed when we begin using new Medicare files that were not previously in the “/raw/” folder (e.g., when additional years have been added).

**Data Use Agreement (DUA):**

In order to use the Medicare data, the Data Use Agreement (DUA) ensures that the research conforms to the CMS’s security requirements. The complete DUA for Amy’s projects can be viewed at /disk/aging/medicare/duaREADME/DUA22559/DUA 22559.pdf.

Under the DUA, here are some actions that are not allowed:

* Medicare data cannot be copied, moved, or downloaded off of the servers.

    * Example 1: Raw data cannot be moved off of the servers and on to a desktop.

    * Example 2: Screenshots of raw data may not be e-mailed or posted on JIRA.

* All summary statistics with a non-zero number of individuals must include at least 11 individuals. In addition, no percentages or other formulas can be used if they effectively result in the display of a cell with 10 individuals or less.

    * Example: A deliverable may not be uploaded to Dropbox with a table stating that there is a 2% 1-year mortality rate with N = 100.

    * See the ResDAC page on the “CMS Cell Size Suppression Policy” for more examples and strategies to comply with the cell size suppression policy: https://www.resdac.org/articles/cms-cell-size-suppression-policy

* Patient and provider identifiers, such as beneficiary ID numbers can never be downloaded off of the servers.

    * Example: When debugging code, it may be helpful to look at the case of a specific individual. It is not permissible to save a file on a desktop noting this beneficiary ID. Instead, this should be noted within a file on the servers.

* It is not permissible to try to identify any individuals in the Medicare data.