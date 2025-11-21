# Supabase Integration Guide - Artists Facebook

## 🚀 Phase 2: Backend Integration

This guide covers the complete Supabase setup for the Artists Facebook platform.

---

## 📦 Installation

```bash
npm install @supabase/supabase-js
```

---

## 🔑 Environment Setup

Create `.env.local` in project root:

```env
VITE_SUPABASE_URL=your_project_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

**Get credentials from:** [Supabase Dashboard](https://app.supabase.com) → Project Settings → API

---

## 🗄️ Database Schema

### Tables

#### 1. **users** (profiles)
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  username TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  avatar_url TEXT,
  cover_image_url TEXT,
  bio TEXT,
  category TEXT, -- 'painter', 'sculptor', etc.
  location TEXT,
  work TEXT,
  education TEXT,
  website TEXT,
  is_verified BOOLEAN DEFAULT false,
  is_professional BOOLEAN DEFAULT false,
  open_for_commissions BOOLEAN DEFAULT false,
  followers_count INTEGER DEFAULT 0,
  following_count INTEGER DEFAULT 0,
  posts_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 2. **posts**
```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  media_url TEXT,
  media_type TEXT, -- 'image', 'video'
  likes_count INTEGER DEFAULT 0,
  comments_count INTEGER DEFAULT 0,
  shares_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 3. **stories**
```sql
CREATE TABLE stories (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  image_url TEXT NOT NULL,
  caption TEXT,
  expires_at TIMESTAMP WITH TIME ZONE DEFAULT (NOW() + INTERVAL '24 hours'),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 4. **marketplace_products**
```sql
CREATE TABLE marketplace_products (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  seller_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  category TEXT NOT NULL,
  condition TEXT, -- 'new', 'used'
  location TEXT,
  images TEXT[], -- Array of image URLs
  status TEXT DEFAULT 'active', -- 'active', 'sold', 'deleted'
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 5. **messages**
```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  sender_id UUID REFERENCES users(id) ON DELETE CASCADE,
  receiver_id UUID REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 6. **groups**
```sql
CREATE TABLE groups (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  description TEXT,
  category TEXT,
  privacy TEXT DEFAULT 'public', -- 'public', 'private'
  cover_image_url TEXT,
  created_by UUID REFERENCES users(id),
  members_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 7. **events**
```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT,
  date DATE NOT NULL,
  time TIME,
  location TEXT,
  category TEXT,
  image_url TEXT,
  created_by UUID REFERENCES users(id),
  attendees_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 🔒 Row Level Security (RLS)

### Enable RLS on all tables

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE stories ENABLE ROW LEVEL SECURITY;
ALTER TABLE marketplace_products ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
```

### RLS Policies

#### Users Table
```sql
-- Users can read all profiles
CREATE POLICY "Public profiles are viewable by everyone"
ON users FOR SELECT
USING (true);

-- Users can update own profile
CREATE POLICY "Users can update own profile"
ON users FOR UPDATE
USING (auth.uid() = id);
```

#### Posts Table
```sql
-- Anyone can read posts
CREATE POLICY "Posts are viewable by everyone"
ON posts FOR SELECT
USING (true);

-- Users can create own posts
CREATE POLICY "Users can create posts"
ON posts FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- Users can update own posts
CREATE POLICY "Users can update own posts"
ON posts FOR UPDATE
USING (auth.uid() = user_id);

-- Users can delete own posts
CREATE POLICY "Users can delete own posts"
ON posts FOR DELETE
USING (auth.uid() = user_id);
```

#### Messages Table
```sql
-- Users can read messages they sent or received
CREATE POLICY "Users can read own messages"
ON messages FOR SELECT
USING (auth.uid() = sender_id OR auth.uid() = receiver_id);

-- Users can send messages
CREATE POLICY "Users can send messages"
ON messages FOR INSERT
WITH CHECK (auth.uid() = sender_id);
```

---

## 📁 Supabase Storage

### Buckets Setup

```sql
-- Create storage buckets
INSERT INTO storage.buckets (id, name, public)
VALUES 
  ('avatars', 'avatars', true),
  ('covers', 'covers', true),
  ('posts', 'posts', true),
  ('stories', 'stories', true),
  ('products', 'products', true);
```

### Storage Policies

```sql
-- Allow public read access
CREATE POLICY "Public Access"
ON storage.objects FOR SELECT
USING (bucket_id IN ('avatars', 'covers', 'posts', 'stories', 'products'));

-- Allow authenticated uploads
CREATE POLICY "Authenticated uploads"
ON storage.objects FOR INSERT
WITH CHECK (bucket_id IN ('avatars', 'covers', 'posts', 'stories', 'products') AND auth.role() = 'authenticated');
```

---

## 🔐 Authentication Setup

### Email/Password
- Set up in Supabase Dashboard → Authentication → Providers
- Enable Email provider

### Google OAuth
1. Enable Google provider in Supabase Dashboard
2. Add Google Client ID and Secret
3. Configure authorized redirect URIs

### Phone Authentication
1. Enable Phone provider
2. Configure SMS provider (Twilio recommended)
3. Add India (+91) to allowed countries

---

## ⚡ Real-time Subscriptions

Enable real-time for tables in Supabase Dashboard:

**Tables to enable:**
- ✅ posts (new posts, likes, comments)
- ✅ messages (chat updates)
- ✅ stories (new stories)

**Configuration:**
```sql
ALTER PUBLICATION supabase_realtime ADD TABLE posts;
ALTER PUBLICATION supabase_realtime ADD TABLE messages;
ALTER PUBLICATION supabase_realtime ADD TABLE stories;
```

---

## 📝 Next Steps

1. **Create Supabase Project** at [supabase.com](https://supabase.com)
2. **Run SQL migrations** in Supabase SQL Editor
3. **Set up storage buckets**
4. **Configure authentication providers**
5. **Enable RLS policies**
6. **Add environment variables**
7. **Install @supabase/supabase-js**
8. **Implement Supabase client** (see supabaseClient.ts)

---

## 🔗 Resources

- [Supabase Docs](https://supabase.com/docs)
- [RLS Guide](https://supabase.com/docs/guides/auth/row-level-security)
- [Storage Guide](https://supabase.com/docs/guides/storage)
- [Realtime Guide](https://supabase.com/docs/guides/realtime)
