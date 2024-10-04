This wiki page covers the risk assessment of the Hike Mate application as a project. For a more general overview of the wiki or a list of the available subjects, refer to [the home page](./Home).

The team identified two main risks that could slow the development of the app down.

1. [Espresso is new to the team](#espresso-is-new-to-the-team)
2. [Most APIs are unknown to the team](#most-apis-are-unknown-to-the-team)

## Espresso is new to the team

Espresso is a new testing framework for many of the team members, which could lead to slow development times when writing tests during the first few weeks, accounting for the time it will take to get used to the framework.

Writing tests should get faster as the weeks go by.

## Most APIs are unknown to the team

The project requires to interact with third-party APIs such as the one of OpenStreetMaps.

The OpenStreetMaps API is free to use, with some restrictions on the number and frequency of queries, which is not a problem for internal testing.

Planning for the long term, the app should be designed so that it is easy to change from the basic, limited API token to a more permissive, possibly paid new API token. This would allow the app to be scaled appropriately if necessary.

Furthermore, the team will have to learn to use the APIs. Because it is an open-source API, OpenStreetMaps is well-documented online and should not be too much of a problem.