# KEERTHANA-R
export default function OruKaviSolKaadhali() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-stone-100 via-green-50 to-stone-200 text-stone-900 font-serif overflow-x-hidden">

      {/* Hero Section */}
      <section className="relative flex items-center justify-center text-center px-6 py-36 overflow-hidden">
        
        {/* Background Image */}
        <div className="absolute inset-0">
          <img
            src="https://images.unsplash.com/photo-1518562180175-34a163b1a9a6?q=80&w=1200"
            alt="Nature"
            className="w-full h-full object-cover opacity-20"
          />
          <div className="absolute inset-0 bg-gradient-to-b from-black/10 to-stone-100"></div>
        </div>

        {/* Content */}
        <div className="relative z-10 max-w-3xl animate-fadeIn">
          <h1 className="text-5xl md:text-7xl font-bold tracking-wide leading-tight">
            Oru Kavi Sol Kaadhali
          </h1>

          <p className="mt-8 text-lg md:text-2xl leading-relaxed text-stone-700">
            “Ungal life story ah sollunga…
            <br />
            athai naan kavithaiya maathitharen ✨”
          </p>

          <button className="mt-10 px-8 py-4 rounded-2xl bg-green-700 text-white text-lg shadow-2xl hover:scale-105 hover:bg-green-800 transition duration-300">
            Un Kadhaiyai Share Pannu
          </button>
        </div>
      </section>

      {/* About */}
      <section className="px-6 py-24 max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
        
        <div>
          <h2 className="text-4xl md:text-5xl font-bold mb-6">
            About The Website
          </h2>

          <p className="text-lg leading-9 text-stone-700">
            Oru Kavi Sol Kaadhali is a poetic space where emotions become verses.
            Visitors can share their real-life stories, heartbreaks, love moments,
            memories, and feelings. Those emotions are transformed into beautiful
            Tamil kavithaigal with soul and meaning.
          </p>
        </div>

        <div className="bg-white/70 backdrop-blur-lg p-10 rounded-3xl shadow-2xl border border-stone-200 hover:scale-105 transition duration-300">
          <p className="italic text-2xl leading-10 text-stone-700">
            “Sila kadhaigal azhugaiya mudiyum…
            <br />
            sila kadhaigal kavithaiya pirakkum.”
          </p>
        </div>
      </section>

      {/* Story Form */}
      <section className="px-6 py-24 bg-stone-100">
        <div className="max-w-3xl mx-auto bg-white rounded-[2rem] shadow-2xl p-8 md:p-12">

          <h2 className="text-4xl md:text-5xl font-bold text-center mb-10">
            Sollu Un Kadhai
          </h2>

          <form className="space-y-6">

            <input
              type="text"
              placeholder="Ungal Peyar"
              className="w-full p-4 rounded-2xl border border-stone-300 bg-stone-50 focus:outline-none focus:ring-2 focus:ring-green-600"
            />

            <select className="w-full p-4 rounded-2xl border border-stone-300 bg-stone-50 focus:outline-none focus:ring-2 focus:ring-green-600">
              <option>Select Mood</option>
              <option>Love</option>
              <option>Pain</option>
              <option>Friendship</option>
              <option>Motivation</option>
            </select>

            <textarea
              rows={7}
              placeholder="Ungal life story ah inga type pannunga..."
              className="w-full p-4 rounded-2xl border border-stone-300 bg-stone-50 focus:outline-none focus:ring-2 focus:ring-green-600"
            ></textarea>

            <button className="w-full py-4 rounded-2xl bg-green-700 text-white text-lg shadow-lg hover:bg-green-800 hover:scale-[1.02] transition duration-300">
              Kavithai Ketka Submit Pannu ✨
            </button>

          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="text-center py-10 text-stone-600 text-sm">
        © 2026 Oru Kavi Sol Kaadhali • Crafted with emotions & poetry ❤️
      </footer>
    </div>
  );
}
