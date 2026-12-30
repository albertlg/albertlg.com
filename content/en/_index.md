---
title: ''
summary: 'Albert López Gálvez — SEO, Content Marketing & AI (LLMs) Consultant. Personal blog with insights on search, content strategy and technology.'
seo:
  title: 'Albert López — SEO, Content Marketing & AI Consultant | albertlg.com'
date: 2024-01-01
type: landing

design:
  spacing: '5rem'

sections:
  # 1 — Hero
  - block: hero
    content:
      title: "Albert L.G. - SEO, Content Marketing & AI Expert"
      text: "🔎 Nothing is found if nothing is sought.<br>I am **Albert López Gálvez** and you are not."
      primary_action:
        text: Read the blog
        url: /en/post/
      secondary_action:
        text: Contact
        url: /en/contact/
    design:
      background:
        image:
          filename: herobg.jpg
          filters:
            brightness: 0.31
          parallax: true
          size: cover
          position: bottom
      css_class: dark

  # 2 — Posts
  - block: collection
    id: posts
    content:
      title: Latest articles
      subtitle: My latest writing
      page_type: post
      count: 6
      offset: 0
      order: desc
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
    design:
      view: article-grid
      columns: 3
      fill_image: true

  # 3 — Tag Cloud
  - block: tag-cloud
    id: tags
    content:
      title: "Popular topics"
      subtitle: "Based on my blog post tags"
  # 4 — Bio
  - block: resume-biography-3
    id: about
    content:
      username: admin
      text: |
        Around 1998 I stumbled upon the Internet while studying computer engineering, and by 2000 it had already pulled me into the industry. I've been a designer, developer, UX specialist, SEO, entrepreneur, executive, mentor, consultant… In short, I've probably taken part in 99% of what makes an online business work — always with passion, enthusiasm, and TEAM spirit.

        Throughout my career I've been lucky to surround myself with people smarter than me. Thanks to endless curiosity and a constant hunger to learn, I've always been driven by what's new, unexplored, optimisable and measurable — especially user experience and content positioning with conversion in mind.

        I've worked at Solostocks (Grupo Intercom), Softonic, Uvinum (which I proudly created and co-founded), Drinks&Co Marketplace, and I've collaborated with many startups. More recently I was involved in CryptoAdvisor.club and dove deep into the crypto world (cryptocurrencies, crypto assets, NFTs, Web3, metaverse, DeFi, etc.).

        Today my professional journey keeps evolving. Since 2022 I've combined my experience with the rise of AI, joining Mindset Digital as partner and SEO Manager — a boutique digital growth agency in Barcelona. Together with Hugo Palomar and the team (Iván González, Jordi Gost…), we're expanding the horizons of marketing and digital presence through SEO for LLMs. On top of that, I'm also immersed in several side projects that I'm truly excited about: VinomadaWine (with Juan Manuel Gonzalvo), Logoteo, TheHowlerMonkeys.club and LeGoodAnfitrión, a mobile app we're building with huge enthusiasm.

        Always moving, always exploring new opportunities and challenges to keep growing and learning in this dynamic digital world. If you're looking for innovation, creativity and experience, here I am!

        Find me if you are looking for something.
      headings:
        about: About me
        education: Education
        interests: Interests

  # 5 — Experience
  - block: resume-experience
    id: experience
    content:
      title: Work experience
      subtitle: My career (or part of it)
      username: admin
    design:
      experience_limit: 4
      show_education: false

  # 6 — Skills
  - block: features
    id: skills
    content:
      title: "Skills"
      subtitle: "How I define myself (or how others define me)"
      items:
        - icon: fa/hand-fist
          name: Tenacious
          description: "101%"
        - icon: fa/asterisk
          name: Detail oriented
          description: "99,99%"
        - icon: fa/champagne-glasses
          name: Convivial attitude
          description: "98%"
        - icon: fa/basketball
          name: Team engagement
          description: "99%"
        - icon: fa/brain
          name: Apprenticeship
          description: "10%"
        - icon: fa/seedling
          name: Eco friendly
          description: "80%"
        - icon: fa/utensils
          name: Gourmand
          description: "100%"
        - icon: fa/heart-pulse
          name: Music
          description: "78%"
        - icon: fa/camera-retro
          name: Photography
          description: "42,8%"

  # 7 — Peti qui peti (latest comic strips)
  - block: collection
    id: peti-qui-peti
    content:
      title: Peti qui peti
      subtitle: Bert, Blus, Blac & Bit
      page_type: peti-qui-peti
      count: 3
      order: desc
      archive:
        enable: true
        text: All strips
    design:
      view: article-grid
      columns: 3
      fill_image: true
      show_read_time: false

  # 8 — Contact
  - block: contact-cta
    id: contact
    content:
      title: "Let's talk"
      text: "If you'd like to discuss an SEO, content or AI project, get in touch."
      buttons:
        - text: Get in touch
          url: /en/contact/
        - text: LinkedIn
          url: https://www.linkedin.com/in/albertlg/

---
