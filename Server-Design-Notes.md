## Sam's Thoughts for the Back End
* Go backend returns basic templates
* Most 'actual' data is returned through AJAX requests from API endpoints
* Templates use AJAX for most things to hit API endpoints that return JSON

#### Potential API Endpoints:

```
/api/simulator/<type>  -->  general simulator of that type
/api/simulation/<sim_id>  -->  specific public simulation saved by user
/api/simulation/<sim_id>/comments
/api/user/<name>
```

#### Data Model:
* Simulation
    * initial_state: <json object>
    * rating: 1.0 - 5.0
    * tags: list of strings
    * description: string
    * comments: list of Comment
    * public: public/private/unlisted(available to those shared)
    * type: kinematics/static/etc.
    * created_by: User
    * thumbnail: blobstore
    * created: timestamp
* User
    * saved_sims: list of Simulation
    * faved_sims: list of Simulation
    * comments: list of Comment
    * type: student/teacher/other
* Comment
    * user: User
    * created: timestamp
    * message: string
    * rating: 1.0 - 5.0
    * replies: list of Comment
* Assignment
    * type: quiz/test/assignment
    * questions --- not fully fleshed out (probably going to need another data type)
    * assoc_sim: Simulation
    * created_by: User
    * shared_with: list of User