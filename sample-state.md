    {
      entities: {
        feeds: {
          1: {
            id: 1,
            title: "The Verge",
            website: "http://www.theverge.com/"
            topics: ["tech"]
          },
          2: {
            id: 2,
            title: "Engadget",
            website: "http://www.engadget.com/",
            topics: ["tech, "gadgets"]
          }
        }

        articles: {
          1: {
            id: 1,
            title: "Really cool new gadget",
            image: "http://www.engadget.com/reallycoolgadget.jpg",
            body: "A really long article about how this gadget will change society",
            published: "Sun, 17 Sep 2017, 10:43:23 PST",
            author: "Guy McGee",
            saved: false,
            tags: ["Tech", "Gadgets", "Life"],
            feedId: 2
          }
        }
      },
      
      ui: {
        loading: true/false
      },
      
      errors: {
        login: ["Incorrect username or password"],
        forms: []
      },
      
      session: {
        currentUser: {
          id: 3,
          username: "bottom_feeder",
          img_url: "https://qph.ec.quoracdn.net/main-qimg-9b839e18ed4ddf3bec6c46bd35c6e815-c"
        }
      }
    }