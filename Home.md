## **Purpose**
This repository contains a set of scripts written in Python that scrape JIRA to collect ticket info and place said information into a SQLite data file.

## **Background**
My company was using JIRA Cloud services, and we did not have a way of easily grabbing data on all of our team's tickets for reporting.  At first, we tried simply exporting search results to Excel. However, JIRA is limited to exporting a maximum of 50 tickets at a time.  Thus, this method required us to export multiple Excel sheets and attempt to paste them together.  This Python script was designed to automatically sign in to JIRA, access the desired search page, and collect info on any tickets that were recently updated and add that info to a repository.

