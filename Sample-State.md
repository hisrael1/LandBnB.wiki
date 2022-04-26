    {
      entities: {
        users: {
          1: {
            id: 1,
            email: "harrisonisrael23@gmail.com",
            first_name: "Harrison",
            last_name: "Israel"
          },
          7: {
            id: 7,
            email: "kyle@appacademy.io",
            first_name: "Kyle",
            last_name: "Ginzburg",
          }
        }
        bookings: {
          3: {
            id: 3,
            check_in_date: 2021-04-25,
            check_out_date: 2021-04-27,
            num_guests: 2,
            guest_id: 1,
            listing_id: 12,
            price: 140.00
          }
        }
        listings: {
          12: {
            id: 12,
            host_id: 7,
            address: "90 Fifth Ave, New York City, NY",
            num_beds: 3,
            max_num_guests: 8,
            description: "Welcome to App Academy. 1,000-hour full-stack web development focused on JavaScript, Ruby/Rails, React.js/Redux, SQL, jQuery, Mern stack, HTML, & CSS.",
            price: 140.00
          }
        },
        reviews: {
          1: {
            id: 1,
            listing_id: 12,
            guest_id: 1,
            rating: 2,
            body: "Great for learning programming but not for sleeping. Was not very comfy. ",
            cleanliness: 5,
            communication: 5
            address: "90 Fifth Ave, New York City, NY",
            check_in: 2021-04-25,
            accuracy: 4,
            value: 2,
          }
        }
      },
      session: {
        currentUserId: 1
      },
      errors: {
        login: ["Invalid credentials"]
      },
      ui: {
        loading: true/false,
        modal: true/false
      }
    }