# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Problems

* A user can get all problems and get a problem's details specified by ID 
  * `GET /api/problems`
  * `GET /api/problems/:id`

## User Solutions

* A user can post a solution for a problem. A user can edit and delete their solution.
  
  * `POST /api/problems/:problemId/solutions`
  * `PUT /api/problems/:problemId/solutions/:solutionId`
  * `DELETE /api/problem/:problemId/solution/:solutionId`

## Problem Rating

* A user can get a problem's rating and post their own rating. A user can also update or delete their rating.
  
  * `POST /api/problems/:problemId/ratings`
  * `PUT /api/problems/:problemId/ratings/:ratingId`
  * `DELETE /api/problems/:problemId/ratings/:ratingId`

## Solution Votes

* A user can get a solution's vote statistics and vote on a solution.

  * `GET /api/solutions/:solutionId/votes`
  * `POST /api/solutions/:solutionId/votes`

## Solved Problems

* A user can mark a problem as solved and uncheck a solved problem.

  * `POST /api/users/:userId/problems-solved/:problemId`
  * `DELETE /api/users/:userId/problems-solved/:problemId`