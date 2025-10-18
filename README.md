-- users (play-money)
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  display_name TEXT,
  balance_cents BIGINT DEFAULT 100000, -- exemplo: 1000.00 play-money
  created_at TIMESTAMP DEFAULT now()
);

-- events ( partidas / corridas)
CREATE TABLE events (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  start_time TIMESTAMP NOT NULL,
  status TEXT DEFAULT 'upcoming', -- upcoming, live, finished
  created_at TIMESTAMP DEFAULT now()
);

-- markets (mercados de aposta por evento)
CREATE TABLE markets (
  id SERIAL PRIMARY KEY,
  event_id INTEGER REFERENCES events(id) ON DELETE CASCADE,
  name TEXT NOT NULL, -- ex: "Resultado final", "Total gols"
  created_at TIMESTAMP DEFAULT now()
);

-- outcomes (opções com odds)
CREATE TABLE outcomes (
  id SERIAL PRIMARY KEY,
  market_id INTEGER REFERENCES markets(id) ON DELETE CASCADE,
  label TEXT NOT NULL, -- ex: "Time A", "Time B", "Empate"
  odds NUMERIC(6,3) NOT NULL DEFAULT 1.50, -- formato decimal (ex: 1.50)
  created_at TIMESTAMP DEFAULT now()
);

-- bets
CREATE TABLE bets (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  outcome_id INTEGER REFERENCES outcomes(id),
  stake_cents BIGINT NOT NULL,
  odds_at_placement NUMERIC(6,3) NOT NULL,
  status TEXT DEFAULT 'pending', -- pending, won, lost, cancelled
  potential_return_cents BIGINT NOT NULL,
  placed_at TIMESTAMP DEFAULT now()
);

-- transactions (apenas para play-money traceability)
CREATE TABLE transactions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  amount_cents BIGINT NOT NULL,
  type TEXT NOT NULL, -- bet_stake, bet_payout, deposit, withdraw (for real-money)
  metadata JSONB,
  created_at TIMESTAMP DEFAULT now()
);
