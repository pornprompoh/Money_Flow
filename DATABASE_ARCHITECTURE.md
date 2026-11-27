# Money Flow — Database Architecture & Schema Blueprint

เอกสารสถาปัตยกรรมโครงสร้างฐานข้อมูลของโปรเจกต์ **Money Flow** ที่สกัดจากการเชื่อมต่อและตรวจสอบฐานข้อมูล Supabase จริงควบคู่กับการสแกนซอร์สโค้ดทั้งหมดในโปรเจกต์ (`money_flow/src/`) เพื่อให้สามารถนำไปสร้างฐานข้อมูลใหม่และสร้างตารางใช้งานต่อได้ทันที

---

## 1. ภาพรวมสถาปัตยกรรมฐานข้อมูล (Overview)

| รายการ | รายละเอียด |
| --- | --- |
| **Platform** | Supabase (Managed PostgreSQL) |
| **Database Engine** | PostgreSQL 17 (`17.6.1.155`) |
| **Connected Project (Original)** | `Money_Flow` (Ref: `rlyylrwmfjylcqrylmpr`, Region: `ap-southeast-1`) |
| **Application Schema** | `public` (จำนวน 2 ตารางหลัก) |
| **Authentication** | Supabase Auth (`auth.users`) — Email / Password |
| **Row Level Security (RLS)** | เปิดใช้งาน (`ENABLED`) ครบทุกตารางใน `public` |
| **Views / Materialized Views** | ไม่มี |
| **Custom Functions / RPCs** | ไม่มี |
| **Triggers** | ไม่มี (ทั้งใน `public` และ `auth.users`) |
| **Enums / Custom Types** | ไม่มี (ใช้ `varchar(10)` แทน) |
| **Storage Buckets** | ไม่มี |
| **Edge Functions** | ไม่มี |
| **Realtime Publications** | ไม่มี |
| **Extensions ที่ติดตั้ง** | `uuid-ossp` (`1.1`), `pgcrypto` (`1.3`), `plpgsql` (`1.0`), `pg_stat_statements` (`1.11`), `supabase_vault` (`0.3.1`) |

### แนวคิดการเก็บข้อมูลของระบบ (Domain Model)
- **Envelope Budgeting (ระบบซองงบประมาณ)**:
  - ตาราง `categories` ทำหน้าที่เป็น "ซองเงิน / หมวดหมู่" ของผู้ใช้แต่ละคน
  - การคำนวณยอดจัดสรรในแต่ละเดือน (หน้า `/budget`) คำนวณแบบไดนามิกจากตาราง `transactions` ของเดือนปัจจุบัน โดย `allocated_amount = SUM(amount WHERE type = 'income')` และ `spent_amount = SUM(amount WHERE type = 'expense')`
  - ซองที่มี `is_savings_target = true` คือ **ซองเงินเก็บหลัก** (ควรมีเพียง 1 ซองต่อผู้ใช้) ใช้รองรับการยกยอดเงินเหลือสิ้นเดือน (Monthly Rollover)
- **Soft Delete สำหรับหมวดหมู่**:
  - การลบ/ซ่อนหมวดหมู่ในหน้า `/budget` จะไม่ลบแถวออกจากฐานข้อมูล แต่จะอัปเดต `is_active = false` เพื่อไม่ให้ประวัติการทำรายการเก่าใน `transactions` สูญหาย
- **Multi-Tenant Isolation ผ่าน RLS**:
  - ทุกแถวใน `categories` และ `transactions` ผูกกับ `user_id` ที่อ้างอิง `auth.users(id)` และควบคุมสิทธิ์ผ่าน Row Level Security (RLS) ให้ผู้ใช้เข้าถึงได้เฉพาะข้อมูลของตนเอง

---

## 2. แผนผังความสัมพันธ์ข้อมูล (ER Diagram)

```mermaid
erDiagram
    AUTH_USERS ||--o{ CATEGORIES : "owns (ON DELETE CASCADE)"
    AUTH_USERS ||--o{ TRANSACTIONS : "owns (ON DELETE CASCADE)"
    CATEGORIES ||--o{ TRANSACTIONS : "categorizes (ON DELETE SET NULL)"

    AUTH_USERS {
        uuid id PK "Supabase Auth User ID"
        varchar email "อีเมลผู้ใช้"
        timestamptz created_at
    }

    CATEGORIES {
        uuid id PK "DEFAULT extensions.uuid_generate_v4()"
        uuid user_id FK "REFERENCES auth.users(id) ON DELETE CASCADE"
        varchar(50) name "NOT NULL - ชื่อหมวดหมู่/ซองเงิน"
        varchar(10) type "NOT NULL - 'expense' | 'income'"
        numeric(10_2) monthly_budget "DEFAULT 0 - งบตั้งต้นต่อเดือน"
        varchar(50) icon_name "NULL - ชื่อไอคอน Lucide"
        timestamptz created_at "DEFAULT now()"
        boolean is_active "DEFAULT true - สถานะเปิดใช้งาน (Soft Delete)"
        boolean is_savings_target "DEFAULT false - ซองเงินเก็บหลัก"
    }

    TRANSACTIONS {
        uuid id PK "DEFAULT extensions.uuid_generate_v4()"
        uuid user_id FK "REFERENCES auth.users(id) ON DELETE CASCADE"
        uuid category_id FK "REFERENCES public.categories(id) ON DELETE SET NULL"
        numeric(10_2) amount "NOT NULL - จำนวนเงิน (บาท)"
        varchar(10) type "NOT NULL - 'income' | 'expense'"
        text note "NULL - โน้ตช่วยจำ"
        timestamptz created_at "DEFAULT now() - วันเวลาที่ทำรายการ"
    }
```

---

## 3. พจนานุกรมข้อมูล (Data Dictionary)

### 3.1 ตาราง `public.categories`
เก็บข้อมูลหมวดหมู่รายรับ-รายจ่าย และซองจัดสรรเงิน (Envelopes) ของผู้ใช้แต่ละราย

| ลำดับ | คอลัมน์ | ชนิดข้อมูล (PostgreSQL) | Nullable | Default | Constraints / หมายเหตุ |
| :---: | --- | --- | :---: | --- | --- |
| 1 | `id` | `uuid` | `NO` | `extensions.uuid_generate_v4()` | `PRIMARY KEY` (`categories_pkey`) |
| 2 | `user_id` | `uuid` | `YES` | `NULL` | `FOREIGN KEY` → `auth.users(id) ON DELETE CASCADE` (`categories_user_id_fkey`) |
| 3 | `name` | `character varying(50)` | `NO` | — | ชื่อหมวดหมู่/ซองเงิน (เช่น `อาหาร`, `เดินทาง`, `เงินเก็บ`) |
| 4 | `type` | `character varying(10)` | `NO` | — | ประเภทหมวดหมู่: `'expense'` หรือ `'income'` (หน้า `/budget` บันทึกเป็น `'expense'` เป็นค่าหลัก) |
| 5 | `monthly_budget` | `numeric(10,2)` | `YES` | `0` | งบประมาณต่อเดือน (ปัจจุบันแอปส่งค่า `0` และคำนวณงบจาก `transactions` แทน) |
| 6 | `icon_name` | `character varying(50)` | `YES` | `NULL` | ชื่อไอคอน Lucide ที่รองรับใน UI: `'Utensils'`, `'Coffee'`, `'Bus'`, `'ShoppingBag'`, `'Briefcase'`, `'PiggyBank'` (หากไม่ตรงจะแสดง `CircleHelp`) |
| 7 | `created_at` | `timestamp with time zone` | `YES` | `now()` | วันเวลาที่สร้างหมวดหมู่ |
| 8 | `is_active` | `boolean` | `YES` | `true` | ใช้ทำ Soft Delete (`true` = แสดงใช้งาน, `false` = ซ่อนไว้) |
| 9 | `is_savings_target` | `boolean` | `YES` | `false` | `true` = ซองเงินเก็บหลัก (ไม่แสดงในโหมดรายจ่าย, แสดงล่างสุดในหน้า `/budget`, และรับเงินยกยอดสิ้นเดือน) |

**Indexes ปัจจุบัน:**
- `categories_pkey`: `CREATE UNIQUE INDEX categories_pkey ON public.categories USING btree (id)`

---

### 3.2 ตาราง `public.transactions`
เก็บประวัติรายการรายรับ-รายจ่ายทั้งหมด รวมถึงรายการยกยอดเงินเหลือสิ้นเดือน (Monthly Rollover)

| ลำดับ | คอลัมน์ | ชนิดข้อมูล (PostgreSQL) | Nullable | Default | Constraints / หมายเหตุ |
| :---: | --- | --- | :---: | --- | --- |
| 1 | `id` | `uuid` | `NO` | `extensions.uuid_generate_v4()` | `PRIMARY KEY` (`transactions_pkey`) |
| 2 | `user_id` | `uuid` | `YES` | `NULL` | `FOREIGN KEY` → `auth.users(id) ON DELETE CASCADE` (`transactions_user_id_fkey`) |
| 3 | `category_id` | `uuid` | `YES` | `NULL` | `FOREIGN KEY` → `public.categories(id) ON DELETE SET NULL` (`transactions_category_id_fkey`) |
| 4 | `amount` | `numeric(10,2)` | `NO` | — | จำนวนเงิน (ต้อง > 0 ตาม validation ฝั่งแอป, สูงสุด 99,999,999.99) |
| 5 | `type` | `character varying(10)` | `NO` | — | ประเภทรายการ: `'income'` (รายรับ/เติมเงินเข้าซอง) หรือ `'expense'` (รายจ่าย/หักจากซอง) |
| 6 | `note` | `text` | `YES` | `NULL` | โน้ตช่วยจำเพิ่มเติม (Optional) |
| 7 | `created_at` | `timestamp with time zone` | `YES` | `now()` | วันเวลาของรายการ ใช้กรองรายวัน/รายเดือน และสามารถระบุเองได้ตอนทำ Monthly Rollover |

**Indexes ปัจจุบัน:**
- `transactions_pkey`: `CREATE UNIQUE INDEX transactions_pkey ON public.transactions USING btree (id)`

---

### 3.3 ตารางระบบ `auth.users` (Supabase Auth)
โปรเจกต์ไม่มีตาราง `profiles` แยก แต่ใช้งานข้อมูลจาก Supabase Auth โดยตรง:
- `user.id` (`uuid`) — ใช้เป็น `user_id` ใน `categories` และ `transactions`
- `user.email` (`text`) — ใช้แสดงผลในหน้า `/profile`

---

## 4. การแมปการใช้งานฐานข้อมูลทั้งโปรเจกต์ (Codebase Usage Map)

จากการสแกนทุกไฟล์ใน `money_flow/src/` พบการเชื่อมต่อและ Query ดังนี้:

| ไฟล์ซอร์สโค้ด | ตาราง / บริการ | การดำเนินการ (Operation) | คอลัมน์และเงื่อนไขที่ใช้ |
| --- | --- | --- | --- |
| `src/lib/supabase.ts` | Supabase Client | Init Client | ใช้ `NEXT_PUBLIC_SUPABASE_URL` และ `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` |
| `src/components/layout/AuthGuard.tsx` | `auth` | `getSession()`, `onAuthStateChange()` | ตรวจสอบ Session และดักจับ `SIGNED_OUT` เพื่อ redirect ไป `/login` |
| `src/app/login/page.tsx` | `auth` | `signInWithPassword()`, `signUp()` | สมัครสมาชิกและเข้าสู่ระบบด้วย `email`, `password` |
| `src/app/profile/page.tsx` | `auth` | `getUser()`, `signOut()` | ดึง `user.email` แสดงผล และออกจากระบบ |
| `src/app/page.tsx` | `auth`, `transactions` | `getUser()`, `INSERT` | บันทึกรายการใหม่ (`user_id`, `amount`, `type`, `category_id`, `note`) |
| `src/components/features/CategorySelector.tsx` | `categories` | `SELECT *` | กรอง `.eq('is_active', true)` (อาศัย RLS กรอง `user_id`), ฝั่ง client กรอง `!is_savings_target` เมื่อ `type === 'expense'` |
| `src/app/dashboard/page.tsx` | `transactions`, `categories` | `SELECT` (Join), `DELETE` | `select('id, amount, type, created_at, note, categories(name, icon_name)')` กรอง `created_at` รายวัน เรียง `created_at DESC` / ลบด้วย `.eq('id', deleteTarget)` |
| `src/app/history/page.tsx` | `transactions`, `categories` | `SELECT` (Join), `DELETE` | `select('id, amount, type, created_at, note, categories(name, icon_name)')` เรียง `created_at DESC` / ลบด้วย `.eq('id', deleteTarget)` |
| `src/app/budget/page.tsx` | `auth`, `categories`, `transactions` | `SELECT`, `INSERT`, `UPDATE` | 1. โหลดงบเดือนปัจจุบัน (`categories.is_active = true` + `transactions` ของเดือนนี้)<br>2. ตรวจเงินเหลือเดือนก่อน (`checkLastMonthLeftovers`)<br>3. ปิดยอด/ยกยอด (`handleMonthlyRollover`): Bulk `INSERT` 2 รายการต่อซอง (`expense` สิ้นเดือนก่อน + `income` ต้นเดือนใหม่เข้าซอง `is_savings_target = true`)<br>4. สร้างซองใหม่ (`handleAddCategory`): อัปเดต `is_savings_target = false` เดิม (ถ้าติ๊กซองเงินเก็บหลัก) แล้ว `INSERT` ซองใหม่<br>5. ซ่อนซอง (`executeHide`): `UPDATE categories SET is_active = false WHERE id = ?` |

> **ข้อควรระวังสำคัญจากการสแกนโค้ด:**
> 1. **ต้องเปิด RLS เสมอ**: หน้า `/budget`, `/dashboard`, `/history` และ `CategorySelector` บาง query ไม่ได้ใส่ `.eq('user_id', user.id)` โดยตรง แต่พึ่งพา RLS Policy ในการแยกข้อมูลผู้ใช้ หากสร้างฐานข้อมูลใหม่โดยไม่เปิด RLS ข้อมูลผู้ใช้จะปนกันทันที
> 2. **ต้องมี Foreign Key `transactions_category_id_fkey`**: หน้า `/dashboard` และ `/history` ใช้ PostgREST embedded relation `categories ( name, icon_name )` ซึ่งจะทำงานไม่ได้หากไม่มี Foreign Key จาก `transactions.category_id` ไปยัง `categories.id`

---

## 5. นโยบายความปลอดภัย (Row Level Security Policies)

ทั้ง 2 ตารางเปิดใช้งาน RLS (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY;`) โดยมี Policy ปัจจุบันดังนี้:

| ตาราง | ชื่อ Policy | Command | Roles | USING Expression |
| --- | --- | :---: | --- | --- |
| `public.categories` | `Users can manage their own categories` | `ALL` | `public` | `(auth.uid() = user_id)` |
| `public.transactions` | `Users can manage their own transactions` | `ALL` | `public` | `(auth.uid() = user_id)` |

---

## 6. สคริปต์ SQL พร้อมรันสร้างฐานข้อมูลใหม่ทันที (Ready-to-Run SQL)

### 6.1 ชุดที่ 1: Exact Schema (ถอดแบบตรง 100% จากฐานข้อมูลปัจจุบัน)

สามารถคัดลอกสคริปต์ด้านล่างทั้งหมดไปวางและกด **Run** ใน **Supabase SQL Editor** ของโปรเจกต์ใหม่เพื่อสร้างโครงสร้างฐานข้อมูลเหมือนเดิมได้ทันที:

```sql
-- ============================================================================
-- Money Flow - Complete Database Schema (Exact Match to Production)
-- Target: Supabase (PostgreSQL 15/17)
-- ============================================================================

-- 1. เปิดใช้งาน Extension สำหรับสร้าง UUID
CREATE EXTENSION IF NOT EXISTS "uuid-ossp" WITH SCHEMA extensions;

-- 2. สร้างตาราง public.categories (หมวดหมู่และซองงบประมาณ)
CREATE TABLE IF NOT EXISTS public.categories (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name VARCHAR(50) NOT NULL,
  type VARCHAR(10) NOT NULL,
  monthly_budget NUMERIC(10, 2) DEFAULT 0,
  icon_name VARCHAR(50),
  created_at TIMESTAMPTZ DEFAULT now(),
  is_active BOOLEAN DEFAULT true,
  is_savings_target BOOLEAN DEFAULT false
);

-- 3. สร้างตาราง public.transactions (ประวัติรายรับ-รายจ่าย)
CREATE TABLE IF NOT EXISTS public.transactions (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  category_id UUID REFERENCES public.categories(id) ON DELETE SET NULL,
  amount NUMERIC(10, 2) NOT NULL,
  type VARCHAR(10) NOT NULL,
  note TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 4. เปิดใช้งาน Row Level Security (RLS)
ALTER TABLE public.categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.transactions ENABLE ROW LEVEL SECURITY;

-- 5. สร้าง RLS Policies (จัดการได้เฉพาะข้อมูลของตนเอง)
DROP POLICY IF EXISTS "Users can manage their own categories" ON public.categories;
CREATE POLICY "Users can manage their own categories"
  ON public.categories
  FOR ALL
  TO public
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

DROP POLICY IF EXISTS "Users can manage their own transactions" ON public.transactions;
CREATE POLICY "Users can manage their own transactions"
  ON public.transactions
  FOR ALL
  TO public
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);
```

---

### 6.2 ชุดที่ 2: Recommended Production Enhancements (แนะนำให้รันเพิ่มเติมเมื่อสร้างฐานข้อมูลใหม่)

ชุดนี้รวบรวมการปรับปรุงประสิทธิภาพและความปลอดภัยจาก **Supabase Database Advisors** (แก้ไขคำเตือน `auth_rls_initplan` และเพิ่ม Indexes สำหรับ query ที่แอปเรียกใช้บ่อย เช่น กรองตาม `user_id`, `created_at` รายวัน/รายเดือน และ `category_id`) โดยยังคงเข้ากันได้กับโค้ดปัจจุบัน 100%:

```sql
-- ============================================================================
-- Money Flow - Recommended Performance & Integrity Enhancements (Optional)
-- รันต่อจากชุดที่ 1 เพื่อเพิ่มประสิทธิภาพและป้องกันข้อมูลผิดพลาด
-- ============================================================================

-- 1. ปรับ RLS Policy ให้ใช้ (select auth.uid()) เพื่อลดการประเมินผลซ้ำทุกแถว (แก้ Advisor: auth_rls_initplan)
DROP POLICY IF EXISTS "Users can manage their own categories" ON public.categories;
CREATE POLICY "Users can manage their own categories"
  ON public.categories
  FOR ALL
  TO authenticated
  USING ((SELECT auth.uid()) = user_id)
  WITH CHECK ((SELECT auth.uid()) = user_id);

DROP POLICY IF EXISTS "Users can manage their own transactions" ON public.transactions;
CREATE POLICY "Users can manage their own transactions"
  ON public.transactions
  FOR ALL
  TO authenticated
  USING ((SELECT auth.uid()) = user_id)
  WITH CHECK ((SELECT auth.uid()) = user_id);

-- 2. เพิ่ม Indexes สำหรับ Query หลักของแอป (Dashboard รายวัน, Budget รายเดือน, History, CategorySelector)
CREATE INDEX IF NOT EXISTS idx_categories_user_active
  ON public.categories (user_id, is_active);

CREATE INDEX IF NOT EXISTS idx_transactions_user_created_at
  ON public.transactions (user_id, created_at DESC);

CREATE INDEX IF NOT EXISTS idx_transactions_category_id
  ON public.transactions (category_id);

-- 3. เพิ่ม Check Constraints ป้องกันข้อมูลผิดประเภทหรือติดลบ
ALTER TABLE public.categories
  DROP CONSTRAINT IF EXISTS categories_type_check,
  ADD CONSTRAINT categories_type_check CHECK (type IN ('income', 'expense'));

ALTER TABLE public.transactions
  DROP CONSTRAINT IF EXISTS transactions_type_check,
  ADD CONSTRAINT transactions_type_check CHECK (type IN ('income', 'expense')),
  DROP CONSTRAINT IF EXISTS transactions_amount_positive_check,
  ADD CONSTRAINT transactions_amount_positive_check CHECK (amount > 0);
```

---

### 6.3 ชุดที่ 3: Seed หมวดหมู่เริ่มต้นสำหรับผู้ใช้ (Optional)

หากต้องการสร้างหมวดหมู่เริ่มต้นให้ผู้ใช้รายใดรายหนึ่งหลังจากสมัครสมาชิกแล้ว (เปลี่ยน `'YOUR_USER_EMAIL'` เป็นอีเมลของผู้ใช้):

```sql
INSERT INTO public.categories (user_id, name, type, monthly_budget, icon_name, is_active, is_savings_target)
SELECT u.id, v.name, v.type, v.monthly_budget, v.icon_name, true, v.is_savings_target
FROM auth.users u
CROSS JOIN (
  VALUES
    ('อาหาร', 'expense', 0, 'Utensils', false),
    ('เดินทาง', 'expense', 0, 'Bus', false),
    ('กาแฟ', 'expense', 0, 'Coffee', false),
    ('ช้อปปิ้ง', 'expense', 0, 'ShoppingBag', false),
    ('เงินเก็บ', 'expense', 0, 'PiggyBank', true)
) AS v(name, type, monthly_budget, icon_name, is_savings_target)
WHERE LOWER(u.email) = LOWER('YOUR_USER_EMAIL');
```

---

## 7. ขั้นตอนการสร้างและเชื่อมต่อฐานข้อมูลใหม่ (Setup Checklist)

1. **สร้างโปรเจกต์ใหม่บน Supabase Dashboard** (แนะนำ Region `ap-southeast-1` Singapore)
2. **สร้างตารางและ RLS**:
   - ไปที่ **SQL Editor** → วางและรันสคริปต์ในหัวข้อ **6.1** (และรัน **6.2** เพิ่มเติมเพื่อประสิทธิภาพสูงสุด)
3. **ตั้งค่า Authentication**:
   - ไปที่ **Authentication → Providers** → ตรวจสอบว่าเปิดใช้งาน **Email** แล้ว
   - *(แนะนำ)* ไปที่ **Authentication → Attack Protection / Password Security** → เปิด **Leaked Password Protection**
4. **ตั้งค่า Environment Variables ในแอป**:
   - แก้ไขไฟล์ `money_flow/.env.local` ด้วยค่าจาก **Project Settings → API Keys**:
     ```env
     NEXT_PUBLIC_SUPABASE_URL=https://<NEW_PROJECT_REF>.supabase.co
     NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<NEW_PUBLISHABLE_KEY>
     ```
5. **ลิงก์โปรเจกต์ผ่าน Supabase CLI (ถ้าใช้งาน CLI)**:
   ```bash
   npx supabase link --workdir money_flow --project-ref <NEW_PROJECT_REF>
   ```
6. **ตรวจสอบความถูกต้องของฐานข้อมูลใหม่ (Verification Query)**:
   ```sql
   SELECT table_name,
          (SELECT relrowsecurity FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
           WHERE n.nspname = 'public' AND c.relname = t.table_name) AS rls_enabled
   FROM information_schema.tables t
   WHERE table_schema = 'public'
   ORDER BY table_name;
   ```
   ผลลัพธ์ควรแสดง `categories` (`rls_enabled = true`) และ `transactions` (`rls_enabled = true`)
