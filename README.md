# rose-lady-ashion```jsx
export default function RoseLadyStore() {
  const products = [
    {
      name: 'Premium Abaya Burka',
      price: '৳ 2490',
      image:
        'https://images.unsplash.com/photo-1617038220319-276d3cfab638?q=80&w=1200&auto=format&fit=crop'
    },
    {
      name: 'Beauty Care Set',
      price: '৳ 1290',
      image:
        'https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?q=80&w=1200&auto=format&fit=crop'
    },
    {
      name: 'Elegant Ladies Dress',
      price: '৳ 1990',
      image:
        'https://images.unsplash.com/photo-1496747611176-843222e1e57c?q=80&w=1200&auto=format&fit=crop'
    },
    {
      name: 'Luxury Hijab Collection',
      price: '৳ 890',
      image:
        'https://images.unsplash.com/photo-1521572267360-ee0c2909d518?q=80&w=1200&auto=format&fit=crop'
    }
  ];

  return (
    <div className="min-h-screen bg-pink-50 text-gray-800">

      {/* Header */}
      <header className="bg-white shadow-md sticky top-0 z-50">
        <div className="max-w-7xl mx-auto flex items-center justify-between px-6 py-4">

          <div>
            <h1 className="text-3xl font-bold text-pink-600">
              Rose Lady Fashion
            </h1>

            <p className="text-sm text-gray-500">
              Bangla & English Fashion Store
            </p>
          </div>

          <nav className="hidden md:flex gap-6 text-lg font-medium">
            <a href="#home" className="hover:text-pink-500">
              Home
            </a>

            <a href="#products" className="hover:text-pink-500">
              Products
            </a>

            <a href="#about" className="hover:text-pink-500">
              About
            </a>

            <a href="#contact" className="hover:text-pink-500">
              Contact
            </a>
          </nav>

          <button className="bg-pink-600 hover:bg-pink-700 text-white px-5 py-2 rounded-xl shadow-lg">
            Shop Now
          </button>

        </div>
      </header>

      {/* Hero Section */}
      <section
        id="home"
        className="relative h-[80vh] flex items-center justify-center text-center"
        style={{
          backgroundImage:
            'url(https://images.unsplash.com/photo-1529139574466-a303027c1d8b?q=80&w=1600&auto=format&fit=crop)',
          backgroundSize: 'cover',
          backgroundPosition: 'center'
        }}
      >

        <div className="absolute inset-0 bg-black/50"></div>

        <div className="relative z-10 max-w-3xl px-6 text-white">

          <h2 className="text-5xl md:text-6xl font-bold leading-tight mb-6">
            Elegant Fashion For Modern Women
          </h2>

          <p className="text-lg md:text-xl mb-8 text-gray-200">
            Discover premium beauty care products, stylish dresses,
            hijabs and luxury burka collections.
          </p>

          <button className="bg-pink-600 hover:bg-pink-700 px-8 py-4 rounded-2xl text-lg font-semibold shadow-2xl">
            Explore Collection
          </button>

        </div>
      </section>

      {/* Categories */}
      <section className="py-16 px-6 max-w-7xl mx-auto">

        <h2 className="text-4xl font-bold text-center mb-12 text-pink-600">
          Our Categories
        </h2>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-8">

          <div className="bg-white rounded-3xl p-8 shadow-xl text-center hover:scale-105 transition duration-300">

            <div className="text-5xl mb-4">👗</div>

            <h3 className="text-2xl font-bold mb-3">
              Fashion Dresses
            </h3>

            <p className="text-gray-600">
              Premium ladies fashion collections with modern style.
            </p>

          </div>

          <div className="bg-white rounded-3xl p-8 shadow-xl text-center hover:scale-105 transition duration-300">

            <div className="text-5xl mb-4">🧕</div>

            <h3 className="text-2xl font-bold mb-3">
              Burka & Hijab
            </h3>

            <p className="text-gray-600">
              Elegant modest wear for every occasion.
            </p>

          </div>

          <div className="bg-white rounded-3xl p-8 shadow-xl text-center hover:scale-105 transition duration-300">

            <div className="text-5xl mb-4">💄</div>

            <h3 className="text-2xl font-bold mb-3">
              Beauty Care
            </h3>

            <p className="text-gray-600">
              Luxury skincare and beauty care essentials.
            </p>

          </div>

        </div>
      </section>

      {/* Products */}
      <section id="products" className="bg-white py-16 px-6">

        <div className="max-w-7xl mx-auto">

          <h2 className="text-4xl font-bold text-center mb-12 text-pink-600">
            Featured Products
          </h2>

          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">

            {products.map((product, index) => (

              <div
                key={index}
                className="bg-pink-50 rounded-3xl overflow-hidden shadow-lg hover:shadow-2xl transition duration-300"
              >

                <img
                  src={product.image}
                  alt={product.name}
                  className="w-full h-72 object-cover"
                />

                <div className="p-5">

                  <h3 className="text-xl font-semibold mb-2">
                    {product.name}
                  </h3>

                  <p className="text-pink-600 text-lg font-bold mb-4">
                    {product.price}
                  </p>

                  <button className="w-full bg-pink-600 hover:bg-pink-700 text-white py-3 rounded-xl font-medium">
                    Add To Cart
                  </button>

                </div>

              </div>

            ))}

          </div>

        </div>
      </section>

      {/* About */}
      <section
        id="about"
        className="py-16 px-6 max-w-6xl mx-auto text-center"
      >

        <h2 className="text-4xl font-bold text-pink-600 mb-6">
          About Rose Lady Fashion
        </h2>

        <p className="text-lg text-gray-700 leading-8">
          Rose Lady Fashion is your trusted destination for premium
          ladies fashion, beauty care products, dresses, hijabs,
          and stylish burka collections.
        </p>

      </section>

      {/* Contact */}
      <section
        id="contact"
        className="bg-pink-600 text-white py-16 px-6"
      >

        <div className="max-w-5xl mx-auto grid md:grid-cols-2 gap-10 items-center">

          <div>

            <h2 className="text-4xl font-bold mb-6">
              Contact Us
            </h2>

            <p className="text-lg mb-4">
              📍 কলেজ রোড, শ্রীমঙ্গল, মৌলভীবাজার
            </p>

            <p className="text-lg mb-4">
              📞 01327866806
            </p>

            <p className="text-lg">
              📧 roseladyfashion2026@gmail.com
            </p>

          </div>

          <div className="bg-white rounded-3xl p-8 text-gray-800 shadow-2xl">

            <h3 className="text-2xl font-bold mb-6">
              Send Message
            </h3>

            <div className="space-y-4">

              <input
                type="text"
                placeholder="Your Name"
                className="w-full border rounded-xl px-4 py-3"
              />

              <input
                type="email"
                placeholder="Your Email"
                className="w-full border rounded-xl px-4 py-3"
              />

              <textarea
                placeholder="Your Message"
                rows="4"
                className="w-full border rounded-xl px-4 py-3"
              ></textarea>

              <button className="bg-pink-600 hover:bg-pink-700 text-white px-6 py-3 rounded-xl w-full font-semibold">
                Submit
              </button>

            </div>

          </div>

        </div>

      </section>

      {/* Footer */}
      <footer className="bg-black text-white text-center py-6">

        <p>
          © 2026 Rose Lady Fashion. All Rights Reserved.
        </p>

      </footer>

      {/* WhatsApp Button */}
      <a
        href="https://wa.me/8801327866806"
        target="_blank"
        rel="noopener noreferrer"
        className="fixed bottom-6 right-6 bg-green-500 hover:bg-green-600 text-white px-5 py-4 rounded-full shadow-2xl text-lg font-bold z-50"
      >
        WhatsApp Order
      </a>

    </div>
  );
}
```
