# THI Green AI Portal

Prototype for UXDM_VCUX, Module 3. An AI wrote the code from the prompts below.

**Live website:** https://manthan3932.github.io/thi-green-ai-portal/

- Design: open `index.html`
- Older designs: open `design_v1.html`, `design_v2.html` and `design_v3.html`
- Wireframe: open `wireframe.html`

## Screenshots

**Home: a 3D campus that you can turn and click**

![Home: a 3D campus that you can turn and click](screenshots/1_home.png)

**Check: prompts, images and API calls, every lit window is 5 Wh**

![Check: prompts, images and API calls, every lit window is 5 Wh](screenshots/2_check.png)

**Result: energy, CO₂, cost, one tip and “What if”**

![Result: energy, CO₂, cost, one tip and “What if”](screenshots/3_result.png)

**Missions: every finished mission plants a tree**

![Missions: every finished mission plants a tree](screenshots/4_missions.png)

**Learn: AI, energy, CO₂, cost, safe use and a quiz**

![Learn: AI, energy, CO₂, cost, safe use and a quiz](screenshots/5_learn.png)

**Digital sketch of the 3D design, made with AI**

![Digital sketch of four phone screens](screenshots/sketch.png)

## Iterations

1. **Wireframe:** 4 screens (Home, Check, Result, Missions), black and white. "Learn" was added for the sources.
2. **Design:** same layout, THI blue, green for tips, yellow for points, big buttons.
3. **Fixes after clicking through:** the Missions page jumped down and hid its title.
4. **New design:** the first one was too plain and not easy to understand. Now a campus picture shows the energy (1 lit window = 5 Wh) and every finished mission plants a tree. New: example weeks, “What if” switches, a tool that puts 3 questions into one prompt, and a small quiz.
5. **Check with the task:** the portal also has to teach cost and environmental impact. CO₂, electricity cost, a year for the whole campus and tips for saving money were added.
6. **Cleaner style:** blue title on every page, white cards with thin borders, simple buttons, and a ring for text and images.
7. **A living campus:** the drawing is now based on the real THI buildings (glass bridge, concrete lecture hall, glass building). The blue tower with the letters THI, the green roof and the solar panels are not on the real campus. The sky follows the time of day, clouds move, stars and lights blink, and a bus and a plane pass by. The button "Day and night" plays 24 hours in 16 seconds. With "reduce motion" on the computer, nothing moves.
8. **3D campus:** I did not like the big picture and the menu at the top. Now the whole screen is a 3D campus. You can turn it and click on the buildings, trees, car, bus, plane, clouds, sun and moon. The menu is at the bottom, there is less text, and API calls and a page about AI, tokens and safe use were added. The 3D needs an internet connection.

## Prompts

**Wireframe:** You are an expert UX designer. Create a low-fidelity wireframe for the THI Green AI Portal and the flow between 4 screens: Home, Check, Result, Missions. Highlight usability, clarity and accessibility. Mobile first, only black, white and grey. Output: HTML.

**Design:** Transform this wireframe into a high-fidelity interactive prototype. Keep the layout and the flow. Colors: blue #003A70, white, grey #F2F2F2, green for tips and yellow for points. Font: Inter or Roboto. WCAG AA contrast, buttons at least 48 pixels high, visible focus for the keyboard.

**Redesign:** Redesign the whole website. It has to be more interactive and more meaningful, with a better UI. The user should directly see what happens. Keep the four screens and the THI blue.

**Theme:** THI blue, white cards with thin borders and simple buttons. Keep the idea, the screens and the text.

**3D campus:** Change the whole theme. No half-screen picture and no menu at the top. Make it modern, with 3D objects, more interaction, little text that shows the information directly, and attractive navigation. Models, sky and moon should look realistic, the lights in the building should blink, and every model should react to a click. All requirements of the task must be fulfilled.

## Numbers

- Text prompt 0.24 Wh: Google (2025), arXiv 2508.15734
- Image 2.9 Wh: Luccioni et al. (2023), arXiv 2311.16863, average of the tested models
- CO₂ 344 g per kWh: Umweltbundesamt (2026), German electricity, estimate for 2025
- Price 37 ct per kWh: BDEW (2026), average for homes
- Phone charge 15 Wh: assumption
- API call 0.24 Wh: assumption, same as one text prompt
- Water 0.26 ml per text prompt: Google (2025), arXiv 2508.15734

All results are rough estimates.
