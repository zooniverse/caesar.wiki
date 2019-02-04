This is the wiki for [Caesar](https://github.com/zooniverse/caesar), a backend automation service for [Panoptes](https://github.com/zooniverse/panoptes). Caesar subscribes to the classification stream produced by Panoptes by use of an Amazon Lambda connected to Kinesis that posts classifications into the REST API Caesar provides.

## Features

1. Configurable automation of simple tasks (subject retirement, promotion, and sorting) in response to classification events
1. A RESTful API for workflow configuration and inspection of results
1. An HTML front-end for workflow configuration and inspection of results
1. A queue-based system for performing work asynchronously
1. Hooks to push intermediate values to external systems for highly custom configurations

## Concepts

Caesar separates the process of responding to classifications into three distinct phases: [feature extraction](Extractors), combining classifications ( [reduction](Reducers) ), and [rule](SubjectRulesUserRules) application.

##Technologies

1. Rails for ORM / API
2. Sidekiq for job queueing
3. Faraday for HTTPS/REST