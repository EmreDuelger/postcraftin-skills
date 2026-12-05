---
name: postcraftin-pro
description: >
  Expert LinkedIn post generator with 6-module user profiling system.
  Generates personalized posts based on identity, voice, audience,
  content strategy, and technical preferences.
  Use this skill when creating LinkedIn posts, running profile interviews,
  or managing user profiles.
compatibility: opencode
version: 1.0.0
---

# postcraftin-pro — LinkedIn Post Generator Skill

## When to Use This Skill

Activate this skill when the user wants to:
- Create a new LinkedIn post (`postcraftin generate -t "topic"`)
- Run or update the user profile interview (`postcraftin onboard`)
- Update a specific profile module (`postcraftin onboard --module voice`)
- Analyze a past post for performance insights
- Get hook suggestions for a given topic
- Manage multiple user profiles

## How to Use This Skill

### Step 1: Create or Update Profile

Run the onboarding interview to set up your 6-module profile:

```bash
# Full interview (all 6 modules)
postcraftin onboard --name myprofile

# Update specific module
postcraftin onboard --name myprofile --module voice

# Update multiple modules
postcraftin onboard --name myprofile --module all
```

Available modules:
- `identity` — Name, job title, company, industry, expertise
- `voice` — Formality, archetype, humor, sentence style
- `audience` — Target roles, industries, seniority, geography
- `content_strategy` — Content pillars, posting frequency, goals
- `technical_preferences` — Language, length, emoji, hashtags, CTA

### Step 2: Generate a Post

```bash
# Basic generation
postcraftin generate -t "Dein Thema hier"

# With specific profile
postcraftin generate -t "Dein Thema hier" --profile myprofile

# With post length
postcraftin generate -t "Dein Thema hier" --length kurz
```

### Step 3: List Profiles

```bash
postcraftin list-profiles
```

---

## Profile System

The skill uses a 6-module user profile system:

### 1. Identity
- name, job_title, company, industry
- years_experience, expertise_areas
- recent_transformation

### 2. Voice
- formality (1-5)
- archetype: analytisch | inspirierend | lehrend | storytelling | provokativ
- humor_level: kein | gelegentlich | regelmäßig
- sentence_style: kurz | mixtur | lang
- personal_ratio: 0-100%

### 3. Audience
- primary_roles, secondary_roles
- industries, seniority_focus
- company_size: Startup | SME | Enterprise
- geography: DACH | EU | Global
- language: DE | EN | DE+EN
- connection_intent: Hire | Follow | Discuss | Buy

### 4. Content Strategy
- pillars: [{name, weight, subtopics, post_types}]
- posting_frequency, preferred_days, preferred_time
- content_goals

### 5. Post History
- top_posts, stylesamples, performance_metrics

### 6. Technical Preferences
- output_language, post_length_target
- emoji_style: None | Minimal | Moderate | Heavy
- hashtag_style: None | Minimal | Standard | Max
- cta_default: Question | Save | Share | Follow | None
- formatting_style, include_hook_suggestion, post_variants_count

---

## Reference Files

See these files for detailed guidance:

- `references/interview-protocol.md` — Full 6-module interview guide
- `references/tone-archetypes.md` — 5 tone profiles with examples
- `references/hook-library.md` — 20+ hook types
- `references/post-formats.md` — 8 LinkedIn formats

---

## Example Workflow

**User wants to create LinkedIn posts.**

1. First run onboarding to set up profile:
   ```bash
   postcraftin onboard --name myprofile
   ```

2. Generate posts with the profile:
   ```bash
   postcraftin generate -t "Was ich aus 10 Jahren Startup gelernt habe"
   ```

3. Or update specific module if tone needs adjustment:
   ```bash
   postcraftin onboard --name myprofile --module voice
   ```

---

## Tips for Better Results

1. **Complete all modules** — More profile data = better personalization
2. **Use specific topics** — "Wie ich mein Team von 3 auf 30 skaliert habe" > "Startups"
3. **Choose correct archetype** — Your archetype determines the tone
4. **Include example posts** — In post_history.stylesamples for Few-Shot learning
5. **Update regularly** — As your content strategy evolves, update the profile