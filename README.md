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
