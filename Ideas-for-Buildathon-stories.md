Ideas for Buildathon stories

Please add to the list! This page is for brainstorming before the Buildathon starts. During the Buildathon, we will all be co-located in the same room, so we will use sticky notes and a whiteboard to manage the workflow.
* Finish designing RESTful URIs for the API. For example, get consensus for the URIs for the endpoints for Issues [75](https://github.com/hackoregon/team-budget/issues/75), [76](https://github.com/hackoregon/team-budget/issues/76), [77](https://github.com/hackoregon/team-budget/issues/77).
* [Issue 87](https://github.com/hackoregon/team-budget/issues/87): Implement paging for /history and /ocrb.
* [Issue 78](https://github.com/hackoregon/team-budget/issues/78): Verify and fix column length specifications for tables; e.g. history.functional_area_name is too short for the data.
* Issues [75](https://github.com/hackoregon/team-budget/issues/75), [76](https://github.com/hackoregon/team-budget/issues/76), [77](https://github.com/hackoregon/team-budget/issues/77): Implement summary endpoints for "total by x", where x = Service Area or Bureau.
* Implement more thorough automated tests for endpoints.
* Implement individual URIs for specific code_types, e.g.
    - /budget/code/service_area_code
    - /budget/code/bureau_code
    - /budget/code/object_code
    - /budget/code/program_code
    - /budget/code/sub_program_code
    - /budget/code/division_code
    - /budget/code/functional_area_code
    - /budget/code/fund_center_code
    - /budget/code/fund_code
* [Issue 18](https://github.com/hackoregon/team-budget/issues/18): Improve API documentation through enhanced Swagger.
* Translate Bash build scripts into Windows-compatible scripts, so that Windows-based developers can participate more easily.
* Enable other return types, e.g. format=csv. Currently, the web services only return JSON.
* Write a [Shiny](https://shiny.rstudio.com/) app that publishes data analyses based on the API. See the early beginnings of such work at https://github.com/smithjd/hack_or_budget and https://github.com/jimtyhurst/budget-explorer