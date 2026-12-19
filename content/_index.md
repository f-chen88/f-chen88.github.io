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
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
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
        Through my coursework and internships, I have worked on generative modeling (rejection sampling for GANs),
        adversarial robustness, and deep learning for medical and scientific imaging.

        I am currently **looking for a 6-month research internship starting in April 2027**, with the goal of pursuing a PhD.
        Feel free to reach out by [e-mail](mailto:franck.chen0@dauphine.eu).
    design:
      columns: '1'
  - block: collection
    id: projects
    content:
      title: Research Projects
      filters:
        folders:
          - projects
    design:
      view: article-grid
      fill_image: false
      columns: 3
      show_date: false
      show_read_time: false
      show_read_more: false
---
