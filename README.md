Prompt:
Read from the documents within the repository to get context for the project I'm about to tell you about. I want to   
  you to create an interactive webpage in the form of a github pages hostable site about thousands of simulated music   
  artists creating songs that a general populous (monte carlo simulation) either love or hate. based on the idea that   
  art is in the eye of the beholder, the only true critic of a piece is the general opinion that comes from many voices 
   speaking together to create an average opinion of a work of art. this opinion, can of course, be informed - this     
  should be a game where you try to rise yourself as an artist to stardom by tricking the general populous with various 
   techniques: mass marketing campaigns, catchy beats and rhythms that stick in heads, lyrics that worm into minds,     
  looks that mirror other popular artists, lying about fame and/or status and/or wealth, bribing and rubbing elbows     
  with top labels and producers to get your songs greater attention, collaborating with more popular artists, careful   
  price manipulation of tickets for in-person shows, and so much more based on everything I've said. Flesh it out and   
  I'll give your product critiques and adjustments to make. Whatever game model best fits something like what I've laid 
   out (perhaps a multi-round (roguelike??) attempt to reach stardom with skill trees that enable different tactics     
  with higher and higher efficacies, and varying moralities (probably the more moral the less effective) would work.    
  Get cooking.

Response:
STARDOM — what's shipped:

  Title Screen — Animated EQ bars, scanline overlay, neon-red glow title with a flicker, subtitle crediting Metropolis &
   Ulam 1949.

  Game Loop (10 rounds):
  - Planning phase — 10 action cards across 3 moral archetypes:
    - Artisan (Write/Record, Tour, Side Hustle) — honest craft, real fans
    - Manipulator (Marketing Blitz, Buy a Feature, Copy the Sound) — borrowed credibility
    - Hustler (Bot Army, Payola, Viral Controversy, Fabricate Your Story) — dark arts
  - Energy system (3/round), money costs, morality penalties shown per card
  - Monte Carlo Simulation — animated canvas reveals 800 listeners one by one, each colored by their reaction
  (love=pink, like=cyan, meh=dark, dislike=orange, hate=void). Uses Box-Muller noise as in the Metropolis-Ulam
  framework.
  - Results phase — Fame delta, audience split bar, randomized press headline, breaking event (scandal risk scales with
  low morality), rival advancement

  Skill Tree (right panel, always visible):
  - Artisan branch: Raw Talent → Lyric Craft → Stage Presence → Cult Following
  - Manipulator branch: Market Timing → Visual Identity → Collab Network → Press Machine
  - Hustler branch: Stream Farm → Payola Pro → Label Corruption → Manufactured
  - Locked until prerequisites owned; cost in skill points (1 per round)

  Persistent HUD: Fame bar, Cash, Morality (color-shifts red when low), live leaderboard with 5 AI rivals, event log,
  market trend indicators for 6 genres.

  Endgame: Win (reach 100) or survive 10 rounds — legacy text varies by morality + fame combo.

Prompt:
I love it! I want you to make it harder though, and add more negative effects long term for immoral actions but have
   short term high efficacy, and reduce the efficacy of moral actions but with less or no negative long term effects.

Response:
What changed:

  HEAT meter (new, 0–100)
  - Every dirty action adds heat: Bot Army +15, Fabricate Story +20, Payola +18, Viral Stunt +12, Marketing Blitz +8,
  etc.
  - Moral actions (Write, Tour, Side Hustle) add zero heat
  - Cards now show 🔥+N heat and a live efficacy warning if heat is already elevated
  - Small natural decay each round (−6 if you rested cleanly, −2 if you didn't)

  Immoral tactics: high short-term, deteriorating long-term
  - All dirty action bonuses are multiplied by heatPenalty = 1 − (heat/100 × 0.85) — at heat 60 you're at ~49%
  efficacy, at heat 85 you're at ~28%
  - Low-susceptibility listeners become increasingly hostile as heat climbs (not just less impressed — they punish you)
  - At heat 50+, even neutral listeners passively subtract score
  - Scandal probability is now heat-driven: heat 35+ = 18% chance, heat 55+ = 40%, heat 75+ = 65%, heat 80+ = 55%
  chance of a CRITICAL event
  - Listener burning: at heat 65+, a fraction of your audience permanently flips hostile each round and is immune to
  all tactics
  - Passive fame decay kicks in at heat 60+ (up to ~4.5/round at heat 90)
  - Fame gain hard-capped when heat > 70 (dirty play can't rocket you to 100 anymore)
  - HEAT_SCANDAL_EVENTS (4 critical events): platform delisting, label drops, viral documentary, FTC investigation —
  each burns 12–20% of your audience permanently

  Moral actions: slightly nerfed, fully stable
  - Base quality/lyric weights trimmed ~10–15%
  - Tour requires fame ≥ 8 (up from 5), costs $3,500 (same), gives back more reliably
  - Side Hustle earns $2,000 (up from $1,800), no heat
  - No interaction with heat system at all — same output regardless of dirty history

  General difficulty
  - Starting cash: $3,500 (down from $5,000)
  - Rivals start at 10–30 fame (up from 5–20), advance faster each round
  - Tour requires fame 8+ (harder to unlock early)
  - Legacy score now penalized by heat: fame×0.5 + morality×0.35 − heat×0.15 + clean_listener_bonus
  - "Hollow Crown" ending if you reach 100 fame but heat is 70+ — you win, but it reads as a loss
