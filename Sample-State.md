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
        type: ["Medical", "Recreational"]

      },
      3: {
        id: 3,
        name: "Cookies Oakland",
        address: "1776 Broadway, Oakland, CA 94612",
        type: ["Medical", "Recreational"]

      },
    },
    orders: {
      1: {
        id: 1,
        userId: 11,
        dispensaryId: 1,
        productId: 1,
        purchaseNum: "ABXGSC710",
        quantity: 1
      },
    2: {
        id: 2,
        userId: 11,
        dispensaryId: 2,
        productId: 2,
        purchaseNum: "NRTNLT510",
        quantity: 2
      }
    },
    products: {
      1: {
        id: 1,
        dispensaryId: 1,
        name: "Half Ounce Jar Ice Cream Cake",
        brand: "Humboldt's Finest",
        price: 120.00,
        category: "Flower",
        size: "1/2 oz",
      },
    2: {
        id: 2,
        dispensaryId: 1,
        name: "Sour Watermelon Fruit Chews - 100 mg THC",
        brand: "Smokiez Edibles",
        price: 16.00,
        category: "Edibles",
        size: "10 pieces per package",
      },
    3: {
        id: 3,
        dispensaryId: 2,
        name: "Sauce - Gelato 41",
        brand: "Alien Labs",
        price: 50.00,
        category: "Live Resin",
        size: "1g",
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
  session: { currentUserId: 11 
        id: 11,
        username: "420goblincore", 
        email: "blaséit@hotmail.com"
      },
    },
}