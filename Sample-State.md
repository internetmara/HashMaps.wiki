```javascript
{
  entities: {
   dispensaries: {
      1: {
        id: 1,
        name: "Blunts n Moore",
        address: "701 66th Ave, Oakland, CA 94621",
        type: "Medical"

      },
      2: {
        id: 2,
        name: "Harborside Oakland",
        address: "1840 Embarcadero, Oakland, CA 94606",
        type: "Medical & Recreational"

      },
      3: {
        id: 3,
        name: "Cookies Oakland",
        address: "1776 Broadway, Oakland, CA 94612",
        type: "Medical & Recreational"

      },
    },
    users: {
      11: {
        id: 11,
        username: "420goblincore", 
        email: "blaséit@hotmail.com"
      },
      25: {
        id: 25,
        username: "alaskan_thunder_truck",
        email: "jazzlettuce@aol.com"
      }
    },
    orders: {
      1: {
        id: 1,
        user_id: 11,
        dispensary_id: 1,
        product_id: 1,
        purchase_num: "ABXGSC710",
        quantity: 1
      },
    2: {
        id: 2,
        user_id: 25,
        dispensary_id: 2,
        product_id: 2,
        purchase_num: "NRTNLT510",
        quantity: 2
      }
    },
    products: {
      1: {
        id: 1,
        dispensary_id: 1,
        name: "Half Ounce Jar Ice Cream Cake",
        brand: "Humboldt's Finest",
        price: 120.00,
        strain: "Ice Cream Cake",
        category: "Flower",
        quantity: "1/2 oz",
        type: "Indica"
      },
    2: {
        id: 2,
        dispensary_id: 1,
        name: "Sour Watermelon Fruit Chews - 100 mg THC",
        brand: "Smokiez Edibles",
        price: 16.00,
        strain: "Blend",
        category: "Edibles",
        quantity: "10 pieces per package",
        type: "Hybrid"
      },
    3: {
        id: 3,
        dispensary_id: 2,
        name: "Sauce - Gelato 41",
        brand: "Alien Labs",
        price: 50.00,
        strain: "Gelato 41",
        category: "Live Resin",
        quantity: "1g",
        type: "Indica"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}