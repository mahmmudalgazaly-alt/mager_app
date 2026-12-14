-- ============================================================
-- مساعد المعلم — الحذف القابل للاسترجاع
-- شغّل الملف ده مرة واحدة في Supabase → SQL Editor.
-- من غيره: الحذف بيفضل محلي على التليفون ومش بيوصل للسحابة.
-- ============================================================

-- عمود الحذف: أي صف فيه قيمة هنا بيتشال من القوائم والتقارير،
-- لكن بياناته بتفضل محفوظة في السحابة (يعني الغلط بيتصلح).
alter table public.students add column if not exists deleted_at timestamptz;
alter table public.classes  add column if not exists deleted_at timestamptz;

-- فهارس عشان فلترة "غير المحذوف" تبقى سريعة
create index if not exists students_teacher_deleted_idx
    on public.students (teacher_id, deleted_at);

create index if not exists classes_teacher_deleted_idx
    on public.classes (teacher_id, deleted_at);

-- فهرس على class_id (كل تحميل لطلاب صف بيفلتر عليه)
-- بيتعمل بس لو العمود موجود من ملف SQL السابق
do $$
begin
    if exists (
        select 1 from information_schema.columns
        where table_schema = 'public'
          and table_name = 'students'
          and column_name = 'class_id'
    ) then
        execute 'create index if not exists students_class_id_idx on public.students (class_id)';
    end if;
end $$;

-- ============================================================
-- استرجاع طالب أو صف اتحذف بالغلط (انسخ السطر وبدّل المعرّف):
--   update public.students set deleted_at = null where id = 'ضع-معرّف-الطالب';
--   update public.classes  set deleted_at = null where id = 'ضع-معرّف-الصف';
-- وبعدها افتح التطبيق، الصف/الطالب هيرجع في القائمة.
-- ============================================================
