```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Luke",
                email: "luke@tattooine.com"
            },
            2: {
                id: 2,
                username: "Anakin",
                email: "darthvader@deathstar.com"
            },
            3: {
                id: 3,
                username: "Yoda",
                email: "master@dagobah.com"
            }
        },
        projects: {
            1: {
                id: 1,
                user_id: 2,
                project_name: "death star"
            },
            2: {
                id; 2,
                user_id: 1,
                project_name: "learn the force"
            }
        },
        stories: {
            1: {
                id: 1,
                project_id: 2,
                name: "learning the force",
                priority_level: 1,
                status: "in progress",
                description: "training to be a jedi master",
                labels: "#jedi",
                requestor_id: 2,
                owner_id: 2,
            }
            2: {
                id: 2,
                project_id: 1,
                name: "build the death start",
                priority_level: 1,
                status: "in progress",
                description: "building the second death star",
                labels: "#empirerulez",
                requestor_id: 2,
                owner_id: 2,
            }
        }
        followers: {
            1: {
                id: 1,
                user_id: 2,
                story_id: 1
            },
            2: {
                id: 2,
                user_id: 2,
                story_id: 2
            }
        },
        reviewers: {
            1: {
                review_type: "QA Testing",
                reviewer_id: 3,
                story_id: 1,
                status: "in review"
            }
        }
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password combination"]
        },
        session: { currentUserId: 25 }
    }
 }
```