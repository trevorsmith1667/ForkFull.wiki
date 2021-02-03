{
  entities: {
    users: {
      28: {
        id: 28, 
        username: "bobbobbington",
        email: "bobbingtonbob@gmail.com"
      }

      5: {
        id: 5, 
        username: "bayeaterallday",
        email: "bayeatereats@gmail.com"
     }

      16: {
        id: 16, 
        username: "noodlenood",
        email: "noodleboy84@gmail.com"
      }
    }
  
    reservations: {
      1: {
        id: 1,
        user_id: 16, 
        restaurant_id: 1, 
        party_size: 2, 
        date: Sat, 15 May 2021,
        time: 18: 00: 00 UTC +00: 00
      }

      2: {
        id: 2,
        user_id: 28, 
        restaurant_id: 24, 
        party_size: 5, 
        date: Sun, 16 May 2021,
        time: 20: 00: 00 UTC +00: 00
      }

      14: {
        id: 14,
        user_id: 5 , 
        restaurant_id: 11, 
        party_size: 2, 
        date: Fri, 28 May 2021,
        time: 15: 00: 00 UTC +00: 00
      }
    }
  
    restaurants: {
      1: {
        id: 1,
        reviewer_id: 16, 
        address: "333 thirtythirty blvd", 
        name: "Scorched Earth Policy",
        about: "We take the hottest, tastiest ingredients found across the world 
        and craft dangerously spicy delicious dishes. Feel the burn",
        cuisine: pain, 
        hours: "10.00-22.00",
        city: "San Francisco",
        phone_number: 666-666-6667
      }

      24: {
        id: 24,
        reviewer_id: 5, 
        address: "460 Mason St", 
        name: "Igloo",
        about: "Here at igloo we take pride in serving you with our own homemade 
        ice. Rediscover your love for ice at Igloo. Complete our North Pole 
        challenge and leave with a free tray!",
        cuisine: "Arctic Nouveau, 
        hours: "24/7",
        city: "San Francisco",
        phone_number: 415-555-4158
      }

      11: {
        id: 11,
        reviewer_id: 28, 
        address: "1851 Post St", 
        name: "Kava Have It",
        about: "A small Kava-Kava bar in the heart of San Francisco with 100% 
        organic gluten free, vegan snacks and beverages",
        cuisine: Healthy, 
        hours: "10.00-22.00",
        city: "San Francisco",
        phone_number: 415-686-7717
      }
    }

    reviews: {
      1: {
        id: 1,
        user_id: 16, 
        restaurant_id: 1,
        rating: 4,
        review: "Ow. Just Ow. will definitely be back to try the 'Death by 
        Dumpling Fire'"
      }

      4: {
        id: 4,
        user_id: 5, 
        restaurant_id: 24,
        rating: 1,
        review: "I sat through a 58 minute wait just to get a bowl of ice 
        cubes???? Is this whole place a joke?"
      }

      8: {
        id: 8,
        user_id: 28, 
        restaurant_id: 11,
        rating: 3,
        review: "Kava tastes like sweaty root juice mixed with a handful of 
        patchouli. Other than that this place rocks! the vegan grilled cheese is 
        incredible. Just please for the love of all things holy DONT order the 
        Kava"
      }
    }

  

}