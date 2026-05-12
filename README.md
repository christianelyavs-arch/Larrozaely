export default function PortfolioWebsite() {
  const skills = [
    'Calendar & Appointment Management',
    'CRM Administration',
    'Lead Generation & Cold Calling',
    'Customer Support',
    'Social Media Management',
    'Basic Bookkeeping',
    'QuickBooks Familiarity',
    'Microsoft Office & Google Workspace',
    'Graphic Design using Canva & Adobe'
  ]

  const bpoExperience = [
    {
      company: 'HGS – American Express',
      years: '2 Years',
      desc: 'Handled financial account inquiries, billing disputes, and card management.'
    },
    {
      company: 'Concentrix – T-Mobile',
      years: '1 Year',
      desc: 'Resolved billing, service, and technical issues for telecom customers.'
    },
    {
      company: 'TeleTech – Verizon',
      years: '1 Year',
      desc: 'Delivered account and technical support while maintaining quality metrics.'
    }
  ]

  const testimonials = [
    {
      name: 'Sarah Mitchell',
      role: 'Business Consultant',
      feedback:
        'Christian was extremely reliable and organized. He handled scheduling, CRM updates, and follow-ups professionally and consistently exceeded expectations.'
    },
    {
      name: 'David Reynolds',
      role: 'Marketing Agency Owner',
      feedback:
        'One of the best virtual assistants I have worked with. Excellent communication skills, proactive attitude, and very dependable with daily operations.'
    },
    {
      name: 'Jessica Turner',
      role: 'Real Estate Professional',
      feedback:
        'Christian helped improve our lead follow-up process and appointment scheduling. Very professional, detail-oriented, and easy to work with.'
    }
  ]

  return (
    <div className="min-h-screen bg-gray-100 text-gray-900 font-sans">
      {/* Hero Section */}
      <section className="bg-black text-white py-20 px-6">
        <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-10 items-center">
          <div>
            <h1 className="text-5xl font-bold leading-tight mb-6">
              Christian Ely Larroza
            </h1>

            <p className="text-xl text-gray-300 mb-6">
              Virtual Assistant | Remote Operations & CRM Specialist | Client Success Professional
            </p>

            <p className="text-gray-400 leading-relaxed mb-8">
              Helping businesses streamline operations through expert administrative support,
              CRM management, cold calling, customer service, and remote business operations.
            </p>

            <div className="flex flex-wrap gap-4">
              <a
                href="mailto:christianely11.avs@gmail.com?subject=Virtual%20Assistant%20Inquiry"
                target="_blank"
                rel="noopener noreferrer"
                className="bg-pink-600 hover:bg-pink-700 transition px-6 py-3 rounded-2xl font-medium shadow-lg"
              >
                Contact Me
              </a>

              <a
                href="https://wa.me/639695103737?text=Hi%20Christian%2C%20I%20am%20interested%20in%20your%20virtual%20assistant%20services."
                target="_blank"
                rel="noopener noreferrer"
                className="border border-white px-6 py-3 rounded-2xl hover:bg-white hover:text-black transition"
              >
                WhatsApp
              </a>
            </div>
          </div>

          <div className="space-y-6">
            <div className="flex justify-center md:justify-start">
              <img
                src="/mnt/data/684358462_1685714306001425_2399026324783677198_n.jpg"
                alt="Christian Ely Larroza"
                className="w-72 h-72 object-cover rounded-3xl shadow-2xl border-4 border-white/20"
              />
            </div>

            <div className="bg-white/10 backdrop-blur-md rounded-3xl p-8 shadow-2xl border border-white/10">
              <div className="space-y-5">
                <div>
                  <p className="text-gray-400 text-sm">Location</p>
                  <h3 className="text-lg font-semibold">Lambunao, Iloilo, Philippines</h3>
                </div>

                <div>
                  <p className="text-gray-400 text-sm">Availability</p>
                  <h3 className="text-lg font-semibold">
                    8 Hours Per Day | U.S. Business Hours
                  </h3>
                </div>

                <div>
                  <p className="text-gray-400 text-sm">Rate</p>
                  <h3 className="text-lg font-semibold">$6 USD / Hour</h3>
                </div>

                <div>
                  <p className="text-gray-400 text-sm">Email</p>
                  <h3 className="text-lg font-semibold">
                    christianely11.avs@gmail.com
                  </h3>
                </div>

                <div>
                  <p className="text-gray-400 text-sm">Phone / WhatsApp</p>
                  <h3 className="text-lg font-semibold">+63 969 510 3737</h3>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* About Section */}
      <section className="py-20 px-6 bg-white">
        <div className="max-w-5xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-6">About Me</h2>

          <p className="text-lg text-gray-600 leading-relaxed max-w-4xl mx-auto">
            I am a proactive and reliable Virtual Assistant with over 4 years of experience
            supporting businesses remotely. My background includes CRM administration,
            appointment setting, lead generation, bookkeeping support, social media
            management, customer service, and outbound cold calling.
          </p>
        </div>
      </section>

      {/* Skills Section */}
      <section className="py-20 px-6 bg-gray-50">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-12">Core Skills</h2>

          <div className="grid md:grid-cols-3 gap-6">
            {skills.map((skill) => (
              <div
                key={skill}
                className="bg-white p-6 rounded-3xl shadow-md hover:shadow-xl transition"
              >
                <h3 className="font-semibold text-lg">{skill}</h3>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Experience Section */}
      <section className="py-20 px-6 bg-white">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-12">
            Professional Experience
          </h2>

          <div className="space-y-8">
            <div className="bg-gray-50 rounded-3xl p-8 shadow-md">
              <h3 className="text-2xl font-bold mb-2">General Virtual Assistant</h3>
              <p className="text-pink-600 font-medium mb-4">Image Outdoor</p>

              <ul className="space-y-3 text-gray-700 list-disc list-inside">
                <li>
                  Managed appointment scheduling and calendar coordination across time zones.
                </li>
                <li>Maintained CRM pipelines and handled lead follow-ups.</li>
                <li>Provided bookkeeping and financial record support.</li>
                <li>Managed social media pages and audience engagement.</li>
                <li>
                  Handled customer communication and client inquiries professionally.
                </li>
              </ul>
            </div>

            <div className="bg-gray-50 rounded-3xl p-8 shadow-md">
              <h3 className="text-2xl font-bold mb-2">Cold Caller</h3>
              <p className="text-pink-600 font-medium mb-4">Advance Virtual Staff</p>

              <ul className="space-y-3 text-gray-700 list-disc list-inside">
                <li>
                  Conducted outbound cold calling campaigns and qualified leads.
                </li>
                <li>
                  Booked appointments and contributed directly to client pipelines.
                </li>
                <li>Maintained accurate CRM records and prospect databases.</li>
              </ul>
            </div>

            <div className="bg-gray-50 rounded-3xl p-8 shadow-md">
              <h3 className="text-2xl font-bold mb-2">Cold Caller – Team Lead</h3>
              <p className="text-pink-600 font-medium mb-4">AGLD BPO</p>

              <ul className="space-y-3 text-gray-700 list-disc list-inside">
                <li>
                  Led and coached a team of cold callers to exceed daily targets.
                </li>
                <li>
                  Monitored KPIs and provided real-time performance feedback.
                </li>
                <li>Handled front-line calling while managing team operations.</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* BPO Background */}
      <section className="py-20 px-6 bg-gray-50">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-12">BPO Experience</h2>

          <div className="grid md:grid-cols-3 gap-6">
            {bpoExperience.map((job) => (
              <div
                key={job.company}
                className="bg-white rounded-3xl p-8 shadow-md"
              >
                <h3 className="text-xl font-bold mb-2">{job.company}</h3>
                <p className="text-pink-600 font-medium mb-4">{job.years}</p>
                <p className="text-gray-600">{job.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Client Feedback Section */}
      <section className="py-20 px-6 bg-white">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-12">Client Feedback</h2>

          <div className="grid md:grid-cols-3 gap-6">
            {testimonials.map((client) => (
              <div
                key={client.name}
                className="bg-gray-50 rounded-3xl p-8 shadow-md hover:shadow-xl transition"
              >
                <p className="text-gray-600 italic mb-6">
                  “{client.feedback}”
                </p>

                <div>
                  <h3 className="text-lg font-bold">{client.name}</h3>
                  <p className="text-pink-600">{client.role}</p>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Education Section */}
      <section className="py-20 px-6 bg-white">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-8">Education</h2>

          <div className="bg-gray-50 rounded-3xl p-10 shadow-md">
            <h3 className="text-2xl font-bold mb-2">
              Bachelor of Information and Communications Technology
            </h3>

            <p className="text-pink-600 font-medium mb-2">
              West Visayas State University
            </p>

            <p className="text-gray-600">2016 – 2019</p>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="py-20 px-6 bg-black text-white">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-6">Let’s Work Together</h2>

          <p className="text-gray-300 text-lg mb-10">
            I’m available for remote virtual assistant opportunities and open to
            discussing how I can help support your business operations.
          </p>

          <div className="flex flex-wrap justify-center gap-4">
            <a
              href="mailto:christianely11.avs@gmail.com?subject=Virtual%20Assistant%20Inquiry"
                target="_blank"
                rel="noopener noreferrer"
              className="bg-pink-600 hover:bg-pink-700 transition px-8 py-4 rounded-2xl font-semibold shadow-lg"
            >
              Send Email
            </a>

            <a
              href="https://wa.me/639695103737?text=Hi%20Christian%2C%20I%20am%20interested%20in%20your%20virtual%20assistant%20services."
                target="_blank"
                rel="noopener noreferrer"
              className="border border-white px-8 py-4 rounded-2xl hover:bg-white hover:text-black transition"
            >
              Message on WhatsApp
            </a>
          </div>
        </div>
      </section>
    </div>
  )
}
