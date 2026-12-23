# NEWS NTD

Calendar 2027 NEWS NTD — program NTD mengikut subunit (GA, TSA, NLJ, RCD, PMI).

- `index.html` — laman web kalendar. Ia membaca program 2027 terus dari Supabase (projek `news-ntd`, jadual `programs`) dan guna data simpanan dalam fail jika Supabase tidak dapat dicapai.
- Data NPOS dan LOU disimpan dalam Supabase tetapi **tidak** dibuka kepada umum (RLS tanpa polisi baca awam).
