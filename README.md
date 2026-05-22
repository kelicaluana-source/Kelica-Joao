export default function WeddingWebsite() {
  return (
    <div className="min-h-screen bg-[#f8f3ef] text-[#5e5148] font-serif">
      {/* HERO */}
      <section
        className="h-screen bg-cover bg-center flex items-center justify-center relative"
        style={{
          backgroundImage:
            "url('https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=2070&auto=format&fit=crop')",
        }}
      >
        <div className="absolute inset-0 bg-black/40" />

        <div className="relative z-10 text-center text-white px-6">
          <p className="tracking-[0.4em] uppercase text-sm mb-4">
            Nosso Casamento
          </p>

          <h1 className="text-6xl md:text-8xl font-light mb-6">
            Kélica & João
          </h1>

          <p className="text-xl md:text-2xl mb-10">
            29 de Novembro de 2026
          </p>

          <a
            href="#convite"
            className="bg-white text-[#5e5148] px-8 py-4 rounded-full text-lg hover:scale-105 transition inline-block"
          >
            Abrir Convite
          </a>
        </div>
      </section>

      {/* CONVITE */}
      <section id="convite" className="py-24 px-6 max-w-5xl mx-auto">
        <div className="text-center mb-16">
          <p className="uppercase tracking-[0.3em] text-sm mb-4">
            Com alegria
          </p>

          <h2 className="text-5xl mb-8">Convidamos você</h2>

          <p className="text-lg leading-9 max-w-3xl mx-auto">
            É com muito amor que convidamos você para celebrar conosco o
            início da nossa nova história. Sua presença tornará esse momento
            ainda mais especial e inesquecível.
          </p>
        </div>

        <div className="grid md:grid-cols-3 gap-8 text-center">
          <div className="bg-white p-8 rounded-3xl shadow-sm">
            <h3 className="text-2xl mb-4">Cerimônia</h3>
            <p>29/11/2026</p>
            <p>10:00h</p>
            <p>Ao ar livre</p>
          </div>

          <div className="bg-white p-8 rounded-3xl shadow-sm">
            <h3 className="text-2xl mb-4">Local</h3>
            <p>Espaço do Casamento</p>
            <p>Barracão - PR</p>
            <p>Brasil</p>
          </div>

          <div className="bg-white p-8 rounded-3xl shadow-sm">
            <h3 className="text-2xl mb-4">Traje</h3>
            <p>Social Elegante</p>
            <p>Tons suaves</p>
            <p>Calçados confortáveis</p>
          </div>
        </div>
      </section>

      {/* CONTAGEM */}
      <section className="bg-[#e8ddd5] py-20 text-center px-6">
        <p className="uppercase tracking-[0.3em] text-sm mb-4">
          Estamos contando os dias
        </p>

        <h2 className="text-5xl mb-6">Faltam 190 dias</h2>

        <p className="text-lg">
          para celebrarmos o momento mais especial das nossas vidas 💍
        </p>
      </section>

      {/* HISTÓRIA */}
      <section className="py-24 px-6 max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <p className="uppercase tracking-[0.3em] text-sm mb-4">
            Nossa História
          </p>

          <h2 className="text-5xl">Como tudo começou</h2>
        </div>

        <div className="grid md:grid-cols-2 gap-12 items-center">
          <img
            src="https://images.unsplash.com/photo-1520854221256-17451cc331bf?q=80&w=1974&auto=format&fit=crop"
            alt="Casal"
            className="rounded-[40px] h-[500px] w-full object-cover"
          />

          <div className="space-y-6 text-lg leading-9">
            <p>
              Nossa história começou de maneira simples, mas desde o primeiro
              momento já existia algo especial.
            </p>

            <p>
              Entre conversas, risadas e sonhos compartilhados, construímos um
              amor leve, verdadeiro e cheio de propósito.
            </p>

            <p>
              Agora estamos prontos para viver o capítulo mais bonito da nossa
              história e queremos você ao nosso lado nesse dia tão importante.
            </p>
          </div>
        </div>
      </section>

      {/* GALERIA */}
      <section className="py-24 bg-white px-6">
        <div className="text-center mb-16">
          <p className="uppercase tracking-[0.3em] text-sm mb-4">
            Memórias
          </p>

          <h2 className="text-5xl">Galeria</h2>
        </div>

        <div className="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
          <img
            src="https://images.unsplash.com/photo-1511285560929-80b456fea0bc?q=80&w=1887&auto=format&fit=crop"
            className="rounded-[30px] h-[350px] w-full object-cover"
          />

          <img
            src="https://images.unsplash.com/photo-1522673607200-164d1b6ce486?q=80&w=1887&auto=format&fit=crop"
            className="rounded-[30px] h-[350px] w-full object-cover"
          />

          <img
            src="https://images.unsplash.com/photo-1515934751635-c81c6bc9a2d8?q=80&w=1887&auto=format&fit=crop"
            className="rounded-[30px] h-[350px] w-full object-cover"
          />
        </div>
      </section>

      {/* RSVP */}
      <section className="py-24 px-6 max-w-4xl mx-auto">
        <div className="text-center mb-16">
          <p className="uppercase tracking-[0.3em] text-sm mb-4">
            RSVP
          </p>

          <h2 className="text-5xl mb-6">Confirme sua presença</h2>

          <p className="text-lg">
            Ficaremos muito felizes em celebrar esse momento com você.
          </p>
        </div>

        <form className="bg-white rounded-[40px] shadow-sm p-10 space-y-6">
          <input
            type="text"
            placeholder="Seu nome"
            className="w-full border border-[#d8cfc9] rounded-2xl p-4 outline-none"
          />

          <input
            type="text"
            placeholder="Quantidade de acompanhantes"
            className="w-full border border-[#d8cfc9] rounded-2xl p-4 outline-none"
          />

          <textarea
            placeholder="Possui restrição alimentar?"
            rows="4"
            className="w-full border border-[#d8cfc9] rounded-2xl p-4 outline-none"
          />

          <button className="w-full bg-[#b8927b] text-white py-4 rounded-2xl text-lg hover:opacity-90 transition">
            Confirmar Presença
          </button>
        </form>
      </section>

      {/* PRESENTES */}
      <section className="bg-[#efe6df] py-24 px-6">
        <div className="max-w-5xl mx-auto text-center">
          <p className="uppercase tracking-[0.3em] text-sm mb-4">
            Lista de Presentes
          </p>

          <h2 className="text-5xl mb-8">Lua de Mel ✈️</h2>

          <p className="text-lg leading-9 max-w-3xl mx-auto mb-12">
            O maior presente é ter você conosco nesse momento tão especial.
            Mas, caso deseje nos presentear, criamos uma lista especial para
            nossa lua de mel.
          </p>

          <div className="flex flex-wrap gap-6 justify-center">
            <button className="bg-white px-8 py-4 rounded-full shadow-sm hover:scale-105 transition">
              Presentear com PIX
            </button>

            <button className="bg-white px-8 py-4 rounded-full shadow-sm hover:scale-105 transition">
              Ver Lista Completa
            </button>
          </div>
        </div>
      </section>

      {/* MAPA */}
      <section className="py-24 px-6 max-w-6xl mx-auto text-center">
        <p className="uppercase tracking-[0.3em] text-sm mb-4">
          Localização
        </p>

        <h2 className="text-5xl mb-10">Como chegar</h2>

        <div className="rounded-[40px] overflow-hidden shadow-sm h-[450px]">
          <iframe
            title="Mapa"
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d115562.20685619587!2d-53.644!3d-26.252"
            width="100%"
            height="100%"
            style={{ border: 0 }}
            allowFullScreen=""
            loading="lazy"
          ></iframe>
        </div>
      </section>

      {/* RODAPÉ */}
      <footer className="bg-[#5e5148] text-white py-16 text-center px-6">
        <h2 className="text-4xl mb-4">Kélica & João</h2>

        <p className="mb-6">29 de Novembro de 2026</p>

        <p className="text-white/70">
          “O amor é a única coisa que cresce à medida que se reparte.”
        </p>
      </footer>
    </div>
  );
}

