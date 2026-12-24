---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # School logos at the very top; height (rem) balances their visual weight
      logos:
        - {name: Université PSL, src: media/logos/header-psl.png, url: "https://psl.eu/", height: 4.25}
        - {name: Université Paris Dauphine-PSL, src: media/logos/header-dauphine.png, url: "https://dauphine.psl.eu/", height: 2}
        - {name: École normale supérieure - PSL, src: media/logos/header-ens.png, url: "https://www.ens.psl.eu/", height: 4.5}
        - {name: Mines Paris - PSL, src: media/logos/header-mines.png, url: "https://www.minesparis.psl.eu/", height: 4}
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 'Biography'
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: false
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: markdown
    content:
      title: 'Research Interests'
      subtitle: ''
      text: |-
        I am interested in **large language models**, **reinforcement learning** and **generative models**.
        Through my coursework and internships, I have worked on generative modeling,
        adversarial robustness, and deep learning for medical and scientific imaging.

        I am currently **looking for a 6-month research internship starting in April 2027**, with the goal of pursuing a PhD.
        Feel free to reach out by [e-mail](mailto:franck.chen0@dauphine.eu).
    design:
      columns: '1'
      background:
        color:
          light: '#f4f5f7'
          dark: '#1f1f1f'
  - block: resume-experience
    id: experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false
  - block: resume-awards
    id: awards
    content:
      title: Awards
      username: me
    design:
      background:
        color:
          light: '#f4f5f7'
          dark: '#1f1f1f'
  - block: contact-info
    id: contact
    content:
      title: Contact
      subtitle: ''
      visit_title: Campus
      connect_title: Get in touch
      address:
        lines:
          - Paris School of AI – Université PSL
          - 16 bis rue de l'Estrapade
          - 75005 Paris, France
      email: franck.chen0@dauphine.eu
      phone: "+33 7 80 54 07 03"
      social:
        - icon: brands/github
          url: https://github.com/f-chen88
        - icon: brands/linkedin
          url: https://www.linkedin.com/in/franck-chen0/
      map_url: https://www.google.com/maps/search/?api=1&query=16+bis+rue+de+l%27Estrapade+75005+Paris
      show_form: false
---
