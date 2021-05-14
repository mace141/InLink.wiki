```js
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: 'Daniel',
        lname: 'Wu',
        headline: 'CTO at AlgoLand',
        location: 'Staten Island, NY, United States',
        summary: 'Code. Eat. Sleep. Repeat.'
      },
      2: {
        id: 2,
        fname: 'Abraham',
        lname: 'Lincoln',
        headline: '16th President of the United States',
        location: 'Kentucky, NY, United States',
        summary: null
      },
      20: {
        id: 20,
        fname: 'Bake',
        lname: 'Reepuff',
        headline: 'Best Baker in NY'
        // maybe imageUrl: "image/path"
      }
    },
    experiences: {
      1: {
        id: 1,
        user_id: 1,
        title: 'CTO',
        employmentType: 'full-time',
        company: 'AlgoLand',
        location: 'New York, New York, United States',
        startDate: 'June 2021',
        endDate: null, // present
        industry: 'Computer Software',
        headline: 'CTO at AlgoLand',
        description: 'Lead technological development',
      },
      2: {
        id: 2,
        user_id: 20,
        title: 'Baker',
        employmentType: 'full-time',
        company: 'Breads & Spreads',
        location: 'New York, New York, United States',
        startDate: 'March 2002',
        endDate: null,
        industry: 'Food',
        headline: 'Best Baker in NY',
        description: 'I baked everything from bagels to souffle.'
      }
    },
    education: {
      1: {
        id: 1,
        user_id: 1,
        school: 'Stony Brook University',
        degree: 'Bachelor of Science - BS',
        field: 'Health Science',
        startYear: 2015,
        endYear: 2019,
        grade: 4.0,
        activities: null,
        description: null,
      },
      2: {
        id: 2,
        user_id: 20,
        school: 'University at Baking',
        degree: 'Bachelor of Baking - BB',
        field: 'Culinary',
        startYear: 1995,
        endYear: 1999,
        grade: 4.0,
        activities: 'Volleyball',
        description: null,
      }
    },
    connections: {
      1: {
        id: 1,
        connectorId: 1,
        connectedId: 2,
        accepted: true
      },
      2: {
        id: 2,
        connectorId: 2,
        connectedId: 20,
        accepted: false
      },
      3: {
        id: 3,
        connectorId: 1,
        connectedId: 20,
        accepted: false
      }
    },
    posts: {
      1: {
        id: 1,
        body: 'App Academy was extremely helpful with my growth as a developer.',
        user_id: 1
      },
      2: {
        id: 2,
        body: 'I challenge all bakers to a baking contest. LMK!',
        user_id: 20
      },
      3: {
        id: 3,
        body: 'They should name this application after my last name.',
        user_id: 2
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Would you recommend that I apply?",
        user_id: 2,
        post_id: 1,
        parent_comment_id: null
      },
      2: {
        id: 2,
        body: 'Yes, of course!',
        user_id: 1,
        post_id: 1,
        parent_comment_id: 1
      },
      3: {
        id: 3,
        body: 'I accept your challenge.',
        user_id: 2,
        post_id: 2,
        parent_comment_id: null
      },
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        likeableId: 3,
        likeableType: 'post'
      },
      2: {
        id: 2,
        userId: 2,
        likeableId: 2,
        likeableType: 'comment'
      },
      3: {
        id: 3,
        userId: 20,
        likeableId: 3,
        likeableType: 'comment'
      }
    }
  },
  session: {
    currentUser: 1
  }, 
  ui: {
    modal: "createPost" 
  },
  errors: {
    login: ["Couldn't find a LinkedIn account associated with this email. Please try again."],
    experiences: ["Please enter your title."],
    education: ["Please enter a school name."],
  }
}
// Modal: ["intro", "experience", "education", "createPost", "editPhoto","postPhoto", "about"]
// Login: ["Please enter a valid username", "Couldn't find a LinkedIn account associated with this email. Please try again.", "Please enter a password", "That's not the right password."]
// Experiences: ["Please enter your title.", "Please enter a company name.", "Please enter a start date."]
// Education: ["Please enter a school name."]
```