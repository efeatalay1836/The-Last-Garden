The Last Garden

A strategy board game about keeping a garden alive - built as a web app. I designed it for a research project testing how well AI models can reason and plan.

Play it on this site: https://thelastgarden.vercel.app

About the project

I wanted to test how well AI models can:
- Share out limited resources
- Plan several turns ahead
- Adapt when something unexpected happens

Most existing games are already in AI training data, so I designed a new one. I then played it against ChatGPT, Gemini and Claude, giving each model the game state every turn and recording its moves.

 How the game works

- 2–4 players each grow and protect their own garden
- Players draw seeds from a shared deck, and each seed is a different plant species with its own attributes
- Random event cards change the game and force players to adapt
- No accounts - players join a game by entering a name

Built with

- Next.js + React for the website
- Supabase for the database (games, players, plants, event cards and actions)
- shadcn/ui for the components
- Vercel for hosting

 
 What was learned

- designing game rules that test a specific skill
- planning a database and connect it to a website
- How to run a fair experiment that compares different AI models
