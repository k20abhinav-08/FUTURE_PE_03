# Task 3 — AI SEO Blog & Content Cluster Generator for Business Websites

A reusable, agency-grade **AI SEO Content Cluster System** that turns verified local business details into **1 long-form Pillar Blog + 4 internally linked Supporting Blogs**, complete with search-intent mapping, H1–H3 structures, local SEO adaptation, and lead-focused CTAs.

---

## 1. Real Business Chosen
- **Business Name:** **Apex Concept Coaching Academy**
- **Category:** Coaching & Educational Institute
- **Location:** FC Road, Shivajinagar, Pune
- **Hours:** 7:30 AM – 8:00 PM (Monday to Saturday)
- **Contact:** `+91 98220 55667` | `admissions@apexconcept.example`
- **Experience:** 8 years of classroom mentoring in Pune
- **Unique Selling Proposition (USP):** Maximum 20 students per batch with weekly individual feedback rather than crowded lecture halls.
- **Verified Offer & Pricing Policy:** Free 2-class diagnostic trial available for new Grade 9–12 students; batch fee schedule shared during a free academic counselling session (zero invented fee claims).

---

## 2. Visual Previews & SEO Content Cluster Strategy
![Task 3 Overview Banner](Screenshots/0-task3-linkedin-banner.png)
![Hub-and-Spoke SEO Cluster Strategy](Screenshots/3-seo-cluster-strategy.png)
![Pillar Blog & On-Page SEO Hub](Screenshots/1-pillar-blog-hub.png)

Instead of publishing disconnected articles, the system plans a **5-article Hub-and-Spoke Cluster** documented in [outputs/KEYWORD_AND_INTENT_STRATEGY.md](outputs/KEYWORD_AND_INTENT_STRATEGY.md) and previewable interactively in [outputs/blog-website.html](outputs/blog-website.html):

1. **Pillar Blog ([outputs/PILLAR_BLOG.md](outputs/PILLAR_BLOG.md)):** *Best Coaching Institute in Pune for Class 9 to 12* (`Commercial Investigation` intent)
2. **Supporting Blog 1 ([outputs/SUPPORTING_BLOGS.md](outputs/SUPPORTING_BLOGS.md)):** *Class 9 & 10 Foundation Coaching on FC Road, Pune* (`Local Transactional` intent)
3. **Supporting Blog 2 ([outputs/SUPPORTING_BLOGS.md](outputs/SUPPORTING_BLOGS.md)):** *Class 11 & 12 Physics, Chemistry & Mathematics Coaching in Shivajinagar, Pune* (`Commercial / Service` intent)
4. **Supporting Blog 3 ([outputs/SUPPORTING_BLOGS.md](outputs/SUPPORTING_BLOGS.md)):** *How to Choose the Right Maths & Science Coaching Institute in Pune* (`Informational` intent)
5. **Supporting Blog 4 ([outputs/SUPPORTING_BLOGS.md](outputs/SUPPORTING_BLOGS.md)):** *Small-Batch Coaching vs. Large Lecture Halls in Pune — Weekend Tests & Doubt FAQs* (`Informational -> Commercial` intent)

All 5 articles are bidirectionally linked with descriptive anchor text and conclude with clear local CTAs.

---

## 3. Simple Prompt Logic
All reusable prompts are kept simple and copy-paste ready in [prompts/SEO_PROMPT_SYSTEM.md](prompts/SEO_PROMPT_SYSTEM.md) and [prompts/seo-prompt-templates.json](prompts/seo-prompt-templates.json):

`Business Facts -> Keyword & Search Intent -> H1–H3 Outline -> Pillar + 4 Supporting Blogs -> Internal Links`

- **Main SEO Cluster Prompt:** Generates the complete 5-article plan from verified business facts without inventing prices or rank claims.
- **4 Short Step-by-Step Prompts:** Keyword & Intent, H1–H3 Outline, Long-Form Blog Writer, and Internal Linking.

---

## 4. Free Tools Used
- **AI & Prompt Engineering:** ChatGPT, Claude, Google Gemini
- **Free SEO & Keyword Research Workflow:** Google Search (Auto-Suggest + People Also Ask), Google Trends, AnswerThePublic

---

## 5. Repository Structure
- `prompts/` — Reusable SEO cluster prompts ([SEO_PROMPT_SYSTEM.md](prompts/SEO_PROMPT_SYSTEM.md), [seo-prompt-templates.json](prompts/seo-prompt-templates.json))
- `outputs/` — Complete SEO Content Pack: [KEYWORD_AND_INTENT_STRATEGY.md](outputs/KEYWORD_AND_INTENT_STRATEGY.md), [PILLAR_BLOG.md](outputs/PILLAR_BLOG.md), [SUPPORTING_BLOGS.md](outputs/SUPPORTING_BLOGS.md), [seo-content-cluster.json](outputs/seo-content-cluster.json), and live HTML preview [blog-website.html](outputs/blog-website.html)
- `Screenshots/` — Ready-to-share visual previews ([Screenshots/README.md](Screenshots/README.md), `0-task3-linkedin-banner.png`, `1-pillar-blog-hub.png`, `2-supporting-blog-fc-road.png`, `3-seo-cluster-strategy.png`)
- `docs/` — [LINKEDIN_AND_CLIENT_HANDOFF.md](docs/LINKEDIN_AND_CLIENT_HANDOFF.md)
