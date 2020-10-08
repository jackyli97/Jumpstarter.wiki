```{
    entities: {
        users: {
            1: {
                id: 1,
                name: "test creator",
                email: "creator@testuser.com",
                biography: "A mechanical engineer with a passion for product innovation.",
                location: "San Francisco, CA"
            },
            2: {
                id: 2,
                name: "test backer",
                email: "backer@testuser.com",
                location: "Indianapolis, IN"
            }
        },
        projects: {
            1: {
                id: 1,
                title: "The Flying Skateboard",
                description: "Just like the one in Back to the Future.",
                risks_and_challenges: "Getting it approved for commercial use and passing states tests."
                authorId: 1,
                amountPledged: 500,
                funding_goal: 10000,
                end_date: 12/01/2020,
                categoryId: 1,
                location: "San Francisco, CA"
               }
        },
        comments: {
            1: {
                id: 1,
                comment: "I cannot wait to see this on the streets!",
                project_id: 1,
                commenter_id: 2,
            }
        },
        rewards: {
            1: {
                id: 1,
                projectId: 1,
                title: "Early Backer Package",
                description: "Pledge $250 and receive an exclusive limited edition colorway and safety kit",
                estimatedDelivery: 01/02/2021,
                shippingLoc: "Worldwide",
                cost: 250,
            }
        },
        backings: {
            1: {
                backerId: 1
                backingAmount: 250
            }
            2: {
                backingAmount: 250
                backerId: 2
                rewardsId: 1
        },
        
        categories: {
            1: {
                categoryName: "Technology"
            }
            2: {
                categoryName: "Photography"
            }
       }
    }
    errors: {
        login: ["The email address and password you entered do not match.]
        search: ["We can't find projects that match your search
Check out a collection of popular and recommended options below"]
    }
    session: { currentUserId: 2 }
    ui: {
        loading: true/false
    }
}