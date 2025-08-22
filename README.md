# Bikram-spoken-English-
Bikram
import React from "react";

const LOGO_PLACEHOLDER = "https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?q=80&w=400&auto=format&fit=crop"; // replace with your own logo URL

const NavLink = ({ href, children }) => ( <a href={href} className="text-teal-900/90 hover:text-teal-900 font-medium"> {children} </a> );

const Feature = ({ title, text, icon }) => (

  <div className="bg-white/70 backdrop-blur-sm rounded-2xl p-6 shadow-sm border border-emerald-100">
    <div className="w-12 h-12 rounded-xl bg-gradient-to-br from-emerald-100 to-teal-200 flex items-center justify-center mb-4">
      {icon}
    </div>
    <h3 className="text-teal-900 text-lg font-semibold mb-2">{title}</h3>
    <p className="text-teal-900/80 leading-relaxed">{text}</p>
  </div>
);const CourseCard = ({ level, points, badge }) => (

  <div className="bg-white rounded-2xl p-6 shadow-md border border-emerald-100 flex flex-col">
    <div className="flex items-center justify-between mb-3">
      <h4 className="text-teal-900 text-xl font-bold">{level}</h4>
      <span className="text-xs px-2 py-1 rounded-full bg-amber-100 text-amber-900 font-semibold border border-amber-200">{badge}</span>
    </div>
    <ul className="space-y-2 text-teal-900/80 mb-6 list-disc list-inside">
      {points.map((p, i) => (
        <li key={i}>{p}</li>
      ))}
    </ul>
    <button className="mt-auto inline-flex items-center justify-center rounded-xl px-4 py-2 bg-gradient-to-r from-teal-600 to-emerald-600 text-white font-semibold shadow hover:opacity-95 focus:outline-none">
      Enroll Now
    </button>
  </div>
);export default function BikramSpokenEnglish() { return ( <div className="min-h-screen bg-gradient-to-br from-emerald-50 via-teal-50 to-emerald-100 text-teal-900"> {/* Navbar */} <header className="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-emerald-100"> <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between"> <div className="flex items-center gap-3"> <img src={LOGO_PLACEHOLDER} alt="Bikram Spoken English logo" className="w-9 h-9 rounded-lg object-cover shadow-sm"/> <div className=""> <div className="text-lg font-extrabold tracking-wide text-teal-800">BIKRAM</div> <div className="text-[10px] tracking-[0.2em] text-teal-800/70">SPOKEN ENGLISH</div> </div> </div> <nav className="hidden md:flex items-center gap-6"> <NavLink href="#features">Features</NavLink> <NavLink href="#courses">Courses</NavLink> <NavLink href="#pricing">Pricing</NavLink> <NavLink href="#contact">Contact</NavLink> </nav> <a href="#contact" className="ml-4 inline-flex items-center rounded-xl px-4 py-2 bg-amber-500 text-white font-semibold shadow hover:bg-amber-600"> Free Demo </a> </div> </header>

{/* Hero */}
  <section className="relative overflow-hidden">
    <div className="absolute -top-32 -left-24 w-80 h-80 bg-emerald-200/50 rounded-full blur-3xl"/>
    <div className="absolute -bottom-24 -right-24 w-96 h-96 bg-teal-200/40 rounded-full blur-3xl"/>

    <div className="max-w-6xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h1 className="text-4xl md:text-5xl font-extrabold leading-tight text-teal-900">
          Speak English with <span className="bg-gradient-to-r from-amber-500 to-amber-600 bg-clip-text text-transparent">Confidence</span>
        </h1>
        <p className="mt-4 text-lg text-teal-900/80">
          Modern, practical lessons designed for students and professionals. Grammar, pronunciation, interviews, and real-life conversations—guided step by step.
        </p>
        <div className="mt-6 flex flex-wrap gap-3">
          <a href="#courses" className="inline-flex items-center rounded-xl px-5 py-3 bg-gradient-to-r from-teal-600 to-emerald-600 text-white font-semibold shadow hover:opacity-95">Explore Courses</a>
          <a href="#contact" className="inline-flex items-center rounded-xl px-5 py-3 border-2 border-teal-700/20 text-teal-900 font-semibold bg-white/70 hover:bg-white">Get a Free Demo</a>
        </div>
        <div className="mt-6 flex items-center gap-4 text-sm text-teal-900/70">
          <div className="flex items-center gap-2"><span className="w-2 h-2 bg-amber-500 rounded-full"/> 1:1 Mentorship</div>
          <div className="flex items-center gap-2"><span className="w-2 h-2 bg-amber-500 rounded-full"/> Interview Practice</div>
          <div className="flex items-center gap-2"><span className="w-2 h-2 bg-amber-500 rounded-full"/> Daily Tasks</div>
        </div>
      </div>

      <div className="relative">
        <div className="aspect-[4/3] rounded-3xl bg-white shadow-md border border-emerald-100 p-6">
          <div className="h-full w-full rounded-2xl bg-gradient-to-br from-teal-600 to-emerald-500 flex items-center justify-center text-white">
            <div className="text-center">
              <div className="text-sm uppercase tracking-widest text-emerald-100/90">Premium Coaching</div>
              <div className="text-3xl md:text-4xl font-extrabold">Bikram Spoken English</div>
              <div className="mt-3 text-emerald-100/90">Fluency • Grammar • Confidence</div>
            </div>
          </div>
        </div>
        <div className="absolute -bottom-4 -left-4 bg-white border border-emerald-100 rounded-2xl shadow px-4 py-3">
          <div className="text-sm font-semibold text-teal-900">98% Students Recommend</div>
          <div className="text-xs text-teal-900/70">Based on recent batches</div>
        </div>
      </div>
    </div>
  </section>

  {/* Features */}
  <section id="features" className="py-12 md:py-16">
    <div className="max-w-6xl mx-auto px-4">
      <div className="text-center mb-10">
        <h2 className="text-3xl md:text-4xl font-extrabold">Why Choose Us</h2>
        <p className="mt-2 text-teal-900/75">A focused, outcome-driven program crafted for Indian students.</p>
      </div>
      <div className="grid md:grid-cols-4 gap-6">
        <Feature
          title="Fluency Drills"
          text="Daily speaking tasks and role-plays to build natural flow."
          icon={<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" className="w-6 h-6 text-teal-800"><path fill="currentColor" d="M12 3a9 9 0 1 0 9 9h-2a7 7 0 1 1-7-7V3z"/></svg>}
        />
        <Feature
          title="Clear Grammar"
          text="Explain-it-like-I'm-12 grammar with instant examples."
          icon={<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" className="w-6 h-6 text-teal-800"><path fill="currentColor" d="M3 5h18v2H3V5zm3 4h12v2H6V9zm-3 4h18v2H3v-2zm3 4h10v2H6v-2z"/></svg>}
        />
        <Feature
          title="Interview Prep"
          text="Mock interviews, feedback, and accent polishing."
          icon={<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" className="w-6 h-6 text-teal-800"><path fill="currentColor" d="M12 12a5 5 0 1 0-5-5a5 5 0 0 0 5 5Zm0 2c-4 0-7 2-7 4v2h14v-2c0-2-3-4-7-4z"/></svg>}
        />
        <Feature
          title="Bilingual Support"
          text="Hindi explanations + English practice for faster learning."
          icon={<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" className="w-6 h-6 text-teal-800"><path fill="currentColor" d="M5 4h14v2H5zm0 4h10v2H5zm0 4h14v2H5zm0 4h10v2H5z"/></svg>}
        />
      </div>
    </div>
  </section>

  {/* Courses */}
  <section id="courses" className="py-12 md:py-16 border-t border-emerald-100">
    <div className="max-w-6xl mx-auto px-4">
      <div className="text-center mb-10">
        <h2 className="text-3xl md:text-4xl font-extrabold">Courses</h2>
        <p className="mt-2 text-teal-900/75">Start from your level and grow fast.</p>
      </div>
      <div className="grid md:grid-cols-3 gap-6">
        <CourseCard
          level="Beginner"
          badge="Start Here"
          points={["Basics of sentence making", "Daily conversation templates", "Pronunciation & sounds"]}
        />
        <CourseCard
          level="Intermediate"
          badge="Popular"
          points={["Tenses mastery & connectors", "Speak without translation", "Presentations & debates"]}
        />
        <CourseCard
          level="Advanced"
          badge="Pro"
          points={["Interview + GD prep", "Accent & articulation", "Email & business English"]}
        />
      </div>
    </div>
  </section>

  {/* Pricing */}
  <section id="pricing" className="py-12 md:py-16">
    <div className="max-w-6xl mx-auto px-4">
      <div className="text-center mb-10">
        <h2 className="text-3xl md:text-4xl font-extrabold">Simple Pricing</h2>
        <p className="mt-2 text-teal-900/75">Premium value at a student-friendly cost.</p>
      </div>
      <div className="grid md:grid-cols-3 gap-6">
        {[
          {name: "Monthly", price: "₹999", features: ["Live group classes", "Assignments", "Community"]},
          {name: "Quarterly", price: "₹2499", features: ["All Monthly +", "Interview practice", "Progress report"]},
          {name: "1:1 Personal", price: "₹4999", features: ["Custom plan", "Daily speaking", "Direct feedback"]},
        ].map((p) => (
          <div key={p.name} className="bg-white rounded-2xl p-6 shadow-md border border-emerald-100">
            <div className="flex items-baseline justify-between mb-2">
              <h3 className="text-xl font-bold text-teal-900">{p.name}</h3>
              <span className="text-sm px-3 py-1 rounded-full bg-emerald-100 text-teal-800 border border-emerald-200">Save 10%</span>
            </div>
            <div className="text-3xl font-extrabold text-teal-900">{p.price}<span className="text-base font-semibold text-teal-900/70">/mo</span></div>
            <ul className="mt-4 space-y-2 text-teal-900/80 list-disc list-inside">
              {p.features.map((f) => <li key={f}>{f}</li>)}
            </ul>
            <a href="#contact" className="mt-6 inline-flex items-center justify-center rounded-xl px-4 py-2 w-full bg-gradient-to-r from-teal-600 to-emerald-600 text-white font-semibold shadow hover:opacity-95">Get Started</a>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Testimonials */}
  <section className="py-12 md:py-16 border-t border-emerald-100">
    <div className="max-w-6xl mx-auto px-4">
      <div className="text-center mb-10">
        <h2 className="text-3xl md:text-4xl font-extrabold">Success Stories</h2>
        <p className="mt-2 text-teal-900/75">Real feedback from real learners.</p>
      </div>
      <div className="grid md:grid-cols-3 gap-6">
        {["I cracked my interview in 2 weeks!", "Now I speak confidently in class.", "Best practice-driven coaching."].map((quote, i) => (
          <div key={i} className="bg-white rounded-2xl p-6 shadow-md border border-emerald-100">
            <div className="text-amber-600 text-2xl">★ ★ ★ ★ ★</div>
            <p className="mt-3 text-teal-900/90">“{quote}”</p>
            <div className="mt-4 text-sm text-teal-900/70">— Student #{i+1}</div>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="py-12 md:py-16">
    <div className="max-w-4xl mx-auto px-4">
      <div className="bg-white rounded-3xl p-8 shadow-md border border-emerald-100">
        <h2 className="text-3xl md:text-4xl font-extrabold mb-2">Book Your Free Demo</h2>
        <p className="text-teal-900/75 mb-6">Fill the form and we’ll reach out on WhatsApp within 24 hours.</p>
        <form className="grid md:grid-cols-2 gap-4">
          <input className="px-4 py-3 rounded-xl border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-300" placeholder="Full Name"/>
          <input className="px-4 py-3 rounded-xl border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-300" placeholder="WhatsApp Number"/>
          <input className="md:col-span-2 px-4 py-3 rounded-xl border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-300" placeholder="Email (optional)"/>
          <textarea className="md:col-span-2 px-4 py-3 rounded-xl border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-300" placeholder="Your goal (e.g., interview / fluency / exam)"></textarea>
          <a
            href="https://wa.me/919647737110?text=Hi%20I%20want%20to%20join%20Bikram%20Spoken%20English"
            target="_blank"
            rel="noopener noreferrer"
            className="md:col-span-2 inline-flex items-center justify-center rounded-xl px-5 py-3 bg-gradient-to-r from-amber-500 to-amber-

