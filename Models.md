# Models
* Product(id: Int, name: String, code: String, price: Double, description: String, stock: Int);
* Order(id: Int, customerId: Int, createdDate: DateTime, description: String, paid: Boolean, delivered: Boolean, deliveryDate: DateTime);
* OrderDetail(id: Int, orderId: Int, productId: Int, quantity: Int, price: Double, totalPrice: Double, discount: Double);
* Customer(id: Int, name: String, address: String, budget: Double);