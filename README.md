# Web Dev Practice

Exercises and guided projects built while working through [Scrimba's Fullstack Developer Path](https://scrimba.com/fullstack-path-c0fullstack). Every folder in this repo is coursework from the path rather than a standalone flagship project—my main builds live in separate repositories on [github.com/Aastik-rai](https://github.com/Aastik-rai).

## Fullstack Path Roadmap

- [ ] HTML & CSS Fundamentals
- [ ] JavaScript Essentials *(in progress — Annoying Cookie Consent Page complete)*
- [ ] Responsive Design & Tailwind CSS
- [ ] Async JavaScript & APIs
- [ ] React
- [ ] Node.js & Express
- [ ] SQL & Databases
- [ ] TypeScript
- [ ] Next.js
- [ ] AI Engineering
- [ ] Testing

## Repository Structure

```text
web-dev-practice/
├── .gitignore
├── README.md
└── javascript-essentials/
    └── annoying cookie consent page/
```

## Run an Exercise Locally

Clone the repository and start any exercise folder (quotes are needed around folder names containing spaces):

```bash
git clone [https://github.com/Aastik-rai/web-dev-practice.git](https://github.com/Aastik-rai/web-dev-practice.git)
cd "web-dev-practice/javascript-essentials/annoying cookie consent page"
npm install
npm start
```

For production builds of Vite-based exercises, run:

```bash
npm run build
```

*(Exercises without `npm start` usually use `npm run dev`—check the folder's `package.json` under `"scripts"` if unsure.)*
