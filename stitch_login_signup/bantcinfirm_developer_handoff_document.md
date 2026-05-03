# Developer Handoff Document: BANTCinfirm Platform

## 1. Project Architecture Overview
BANTCinfirm is a multi-tenant enterprise intelligence platform for WhatsApp Meta. The frontend is built with high-fidelity HTML/Tailwind CSS, designed for deployment on Vercel with a Supabase backend.

---

## 2. Global Design System (BANTC Sovereign)
**Primary Color:** `#003366` (Deep Blue - Authoritative, Stable)
**Accent Color:** `#FFCC00` (Yellow - Highlight, Compliance Status)
**Typography:** 
- **Headlines:** Manrope (Bold/ExtraBold)
- **Body:** Inter (Medium/Regular)
**Spacing & Layout:** 
- 64px (16rem) fixed sidebar width
- 16px (4rem) top bar height
- Responsive container: Max-width fluid with standard enterprise padding (px-8)

---

## 3. Recommended Data Schema (Supabase)

### `organizations` (Tenants)
- `id`: uuid (primary key)
- `name`: text
- `domain`: text (unique)
- `waba_id`: text (WhatsApp Business Account ID)
- `compliance_status`: enum (healthy, warning, restricted)
- `billing_tier`: text (e.g., "Enterprise Plus")

### `agents`
- `id`: uuid (primary key)
- `org_id`: uuid (foreign key)
- `full_name`: text
- `email`: text
- `role`: enum (admin, support_lead, agent, compliance_officer)
- `status`: enum (active, invited, suspended)
- `avatar_url`: text

### `messages` (Campaigns & Chats)
- `id`: uuid
- `org_id`: uuid
- `type`: enum (bulk, individual, bot)
- `content`: jsonb
- `status`: enum (sent, delivered, read, failed)
- `metadata`: jsonb (includes sentiment score, AI deflection tag)

---

## 4. Component Mapping & Logic

### Shared Navigation (`SideNavBar`)
- **Logic:** Highlights active route based on window path.
- **State:** Desktop persistent; mobile toggleable.
- **Primary Action:** "Add Agent" (Global CTA) or "Upgrade Plan" depending on role.

### Analytics Engine (`Detailed Analytics`)
- **Endpoints needed:** 
    - `GET /metrics/throughput`: Aggregated 30-day message counts.
    - `GET /metrics/agent-performance`: Resolution times and CSAT scores.
    - `GET /metrics/sentiment`: Real-time analysis of the message stream.

### Compliance Guard (`Bulk Sender`)
- **Intervention Logic:** The UI includes a "Real-time Policy Guard." This should be an edge function that validates `.csv` recipient lists against Meta's opt-out registry and template approval status before `POST`ing to the campaign queue.

---

## 5. Deployment Strategy
1. **GitHub:** Initialize a repository and push the exported HTML/CSS files.
2. **Supabase:** Initialize the schema using the SQL Editor based on Section 3.
3. **Vercel:** Connect the GitHub repository. Use Vercel Environment Variables for your `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
4. **Auth:** Utilize Supabase Auth for the Login/Signup flow ({{DATA:SCREEN:SCREEN_7}}).

---

## 6. Asset Inventory
- **Logo:** BANTCinfirm (SVG)
- **Icons:** Lucide Icons / Google Material Symbols (Rounded)
- **Avatars:** High-resolution enterprise placeholder set.