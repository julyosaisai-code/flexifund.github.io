import React from "react";
        <h2 className="text-3xl font-semibold text-center mb-12">How It Works</h2>
        <div className="grid md:grid-cols-3 gap-6 text-center">
          {[
            "Submit your application online.",
            "Get quick review and approval.",
            "Receive funds and repay flexibly.",
          ].map((step, i) => (
            <Card key={i} className="rounded-2xl shadow-sm">
              <CardContent className="p-6">
                <p className="text-lg font-medium">Step {i + 1}</p>
                <p className="mt-2">{step}</p>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

            {/* Loan Application Section */}
      <section className="py-16 px-6 bg-blue-50">
        <h2 className="text-3xl font-semibold text-center mb-10">Apply for Funding</h2>
        <form className="max-w-3xl mx-auto grid gap-4">
          <input className="p-3 rounded-xl border" placeholder="Full Name" />
          <input className="p-3 rounded-xl border" placeholder="Phone Number" />
          <input className="p-3 rounded-xl border" placeholder="Email Address" />
          <input className="p-3 rounded-xl border" placeholder="Requested Loan Amount" />
          <select className="p-3 rounded-xl border">
            <option>Purpose of Loan</option>
            <option>Personal</option>
            <option>Business</option>
            <option>Emergency</option>
          </select>
          <textarea className="p-3 rounded-xl border" placeholder="Additional Details"></textarea>
          <Button className="rounded-2xl py-3 text-lg">Submit Application</Button>
        </form>
      </section>

      {/* Loan Calculator Section */}
      <section className="py-16 px-6 max-w-4xl mx-auto text-center">
        <h2 className="text-3xl font-semibold mb-6">Loan Calculator</h2>
        <p className="mb-6">Estimate your repayment amount based on your loan size.</p>
        <div className="grid gap-4">
          <input className="p-3 rounded-xl border" placeholder="Loan Amount" />
          <input className="p-3 rounded-xl border" placeholder="Interest Rate (%)" />
          <input className="p-3 rounded-xl border" placeholder="Repayment Months" />
          <Button className="rounded-2xl py-3">Calculate</Button>
        </div>
      </section>

      {/* Contact Section */}
      <section className="py-16 px-6 bg-gray-100 text-center">
        <h2 className="text-3xl font-semibold mb-6">Contact Us</h2>
        <p className="mb-4">Have questions or ready to apply? Reach out today.</p>
        <div className="space-y-2">
          <p>Email: info@flexifund.com</p>
          <p>Phone: +691 XXX XXXX</p>
        </div>
        <Button className="mt-6 rounded-2xl px-6 py-3">Start Application</Button>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-white text-center py-6">
        <p>© {new Date().getFullYear()} July-o’s FlexiFund. All rights reserved.</p>
      </footer>
    </div>
  );
}
