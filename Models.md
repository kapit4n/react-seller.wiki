# Models
* Product(id: Int, name: String, code: String, price: Double, description: String, stock: Int);
* Order(id: Int, customer: Int, createdDate: DateTime, description: String, paid: Boolean, delivered: Boolean, deliveryDate: DateTime);
* OrderDetail(id: Int, order: Int, product: Int, quantity: Int, price: Double, totalPrice: Double, discount: Double);
* Customer(id: Int, name: String, address: String, budget: Double);

## /* Generate models SDK */
* npm install --save @mean-expert/{loopback-component-realtime,loopback-sdk-builder}
* cd to/loopback/project
* cd client

## /* Generate relations SDK */
* apic loopback:relation
