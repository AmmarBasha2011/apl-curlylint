# مكتبة curlylint للغة APL

مكتبة curlylint للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `curlylint`.

## التثبيت

```
عمار مكتبة تحميل curlylint
```

أو من داخل مشروعك:

```apl
استورد curlylint
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `curlylint`، فلازم تكون متسطبة:

```
pip install curlylint
```

## الكلمات اللي بتضيفها

**215 عنصراً عربياً** (الدوال: 205، الثوابت: 10).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كورليلينت_إعداد_اقرأ_بيبروجيكت_تومل` | `curlylint.config.read_pyproject_toml` | دالة |
| `كورليلينت_إعداد_بارس_بيبروجيكت_تومل` | `curlylint.config.parse_pyproject_toml` | دالة |
| `كورليلينت_إعداد_جد_بيبروجيكت_تومل` | `curlylint.config.find_pyproject_toml` | دالة |
| `كورليلينت_إعداد_جين_تيمبلات_فيليس_ين_دير` | `curlylint.config.gen_template_files_in_dir` | دالة |
| `كورليلينت_إعداد_فرّغ_تومل_إعداد` | `curlylint.config.dump_toml_config` | دالة |
| `كورليلينت_است_اتريبوت` | `curlylint.ast.Attribute` | دالة |
| `كورليلينت_است_جينجا` | `curlylint.ast.Jinja` | دالة |
| `كورليلينت_است_جينجا_تاج` | `curlylint.ast.JinjaTag` | دالة |
| `كورليلينت_است_جينجا_فاريابل` | `curlylint.ast.JinjaVariable` | دالة |
| `كورليلينت_است_جينجا_كومينت` | `curlylint.ast.JinjaComment` | دالة |
| `كورليلينت_است_جينجا_وبتيونال_كونتينير` | `curlylint.ast.JinjaOptionalContainer` | دالة |
| `كورليلينت_است_جينجا_يليمينت` | `curlylint.ast.JinjaElement` | دالة |
| `كورليلينت_است_جينجا_يليمينت_جزء` | `curlylint.ast.JinjaElementPart` | دالة |
| `كورليلينت_است_سلاش` | `curlylint.ast.Slash` | دالة |
| `كورليلينت_است_كلوسينج_تاج` | `curlylint.ast.ClosingTag` | دالة |
| `كورليلينت_است_كومينت` | `curlylint.ast.Comment` | دالة |
| `كورليلينت_است_لوكاتيون` | `curlylint.ast.Location` | دالة |
| `كورليلينت_است_نص` | `curlylint.ast.String` | دالة |
| `كورليلينت_است_نود` | `curlylint.ast.Node` | دالة |
| `كورليلينت_است_وبينينج_تاج` | `curlylint.ast.OpeningTag` | دالة |
| `كورليلينت_است_يليمينت` | `curlylint.ast.Element` | دالة |
| `كورليلينت_است_ينتيجير` | `curlylint.ast.Integer` | دالة |
| `كورليلينت_است_ينتيربولاتيد` | `curlylint.ast.Interpolated` | دالة |
| `كورليلينت_است_ينتيربولاتيد_أساس` | `curlylint.ast.InterpolatedBase` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير` | `curlylint.parse_test.TestParser` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_اترس` | `curlylint.parse_test.TestParser.test_attrs` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_اتريبوت` | `curlylint.parse_test.TestParser.test_attribute` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_اتريبوت_قيمة` | `curlylint.parse_test.TestParser.test_attribute_value` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_تاج_اسم` | `curlylint.parse_test.TestParser.test_tag_name` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_بلوكس` | `curlylint.parse_test.TestParser.test_jinja_blocks` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_افتح_أغلق_كونفيجوريد` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_open_close_configured` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_افتح_أغلق_كونفيجوريد_ديبريكاتيد` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_open_close_configured_deprecated` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_افتح_أغلق_ونكونفيجوريد` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_open_close_unconfigured` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_افتح_ميدل_أغلق` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_open_middle_close` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_افتح_ميدل_أغلق_ونكونفيجوريد` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_open_middle_close_unconfigured` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كوستوم_تاج_سيلف_كلوسينج` | `curlylint.parse_test.TestParser.test_jinja_custom_tag_self_closing` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_كومينت` | `curlylint.parse_test.TestParser.test_jinja_comment` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_جينجا_وهيتيسباك_كونترولس` | `curlylint.parse_test.TestParser.test_jinja_whitespace_controls` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_دوكتيب` | `curlylint.parse_test.TestParser.test_doctype` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_راو_نص_يليمينتس` | `curlylint.parse_test.TestParser.test_raw_text_elements` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_سيلف_كلوسينج_يليمينتس` | `curlylint.parse_test.TestParser.test_self_closing_elements` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_كامل_دوكومينت` | `curlylint.parse_test.TestParser.test_whole_document` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_كلوسينج_تاج` | `curlylint.parse_test.TestParser.test_closing_tag` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_كومينت` | `curlylint.parse_test.TestParser.test_comment` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_وبتيونال_كونتينير` | `curlylint.parse_test.TestParser.test_optional_container` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_وبينينج_تاج` | `curlylint.parse_test.TestParser.test_opening_tag` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_وبينينج_تاج_اتريبوتيس_نو_سباك` | `curlylint.parse_test.TestParser.test_opening_tag_attributes_no_space` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_وبينينج_تاج_جينجا_بلوك_اتريبوتيس_وهيتيسباك_بعد` | `curlylint.parse_test.TestParser.test_opening_tag_jinja_block_attributes_whitespace_after` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_وبينينج_تاج_جينجا_بلوك_اتريبوتيس_وهيتيسباك_قبل_37` | `curlylint.parse_test.TestParser.test_opening_tag_jinja_block_attributes_whitespace_before_37` | دالة |
| `كورليلينت_بارس_تيست_تيست_بارسير_تيست_يليمينت` | `curlylint.parse_test.TestParser.test_element` | دالة |
| `كورليلينت_بارس_تيست_تيست_وتيل` | `curlylint.parse_test.TestUtil` | دالة |
| `كورليلينت_بارس_تيست_تيست_وتيل_تيست_دومي_لوكاتيون` | `curlylint.parse_test.TestUtil.test_dummy_location` | دالة |
| `كورليلينت_بارس_تيست_دومي_لوكاتيون` | `curlylint.parse_test.DummyLocation` | دالة |
| `كورليلينت_بارس_تيست_ويث_دومي_لوكاتيونس` | `curlylint.parse_test.with_dummy_locations` | دالة |
| `كورليلينت_بارس_كومبين_لوكاتيونس` | `curlylint.parse.combine_locations` | دالة |
| `كورليلينت_بارس_لوكات` | `curlylint.parse.locate` | دالة |
| `كورليلينت_بارس_ماك_اتريبوت_بارسير` | `curlylint.parse.make_attribute_parser` | دالة |
| `كورليلينت_بارس_ماك_اتريبوت_قيمة_بارسير` | `curlylint.parse.make_attribute_value_parser` | دالة |
| `كورليلينت_بارس_ماك_اتريبوتيس_بارسير` | `curlylint.parse.make_attributes_parser` | دالة |
| `كورليلينت_بارس_ماك_بارسير` | `curlylint.parse.make_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_بارسير` | `curlylint.parse.make_jinja_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_تاج_بارسير` | `curlylint.parse.make_jinja_tag_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_تاج_ليك_بارسير` | `curlylint.parse.make_jinja_tag_like_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_وبتيونال_كونتينير_بارسير` | `curlylint.parse.make_jinja_optional_container_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_يليمينت_بارسير` | `curlylint.parse.make_jinja_element_parser` | دالة |
| `كورليلينت_بارس_ماك_جينجا_يليمينت_جزء_بارسير` | `curlylint.parse.make_jinja_element_part_parser` | دالة |
| `كورليلينت_بارس_ماك_راو_نص_يليمينت_بارسير` | `curlylint.parse.make_raw_text_element_parser` | دالة |
| `كورليلينت_بارس_ماك_كلوسينج_تاج_بارسير` | `curlylint.parse.make_closing_tag_parser` | دالة |
| `كورليلينت_بارس_ماك_كوتيد_نص_اتريبوت_بارسير` | `curlylint.parse.make_quoted_string_attribute_parser` | دالة |
| `كورليلينت_بارس_ماك_كونتينير_يليمينت_بارسير` | `curlylint.parse.make_container_element_parser` | دالة |
| `كورليلينت_بارس_ماك_وبينينج_تاج_بارسير` | `curlylint.parse.make_opening_tag_parser` | دالة |
| `كورليلينت_بارس_ماك_يليمينت_بارسير` | `curlylint.parse.make_element_parser` | دالة |
| `كورليلينت_بارس_ونتيل` | `curlylint.parse.until` | دالة |
| `كورليلينت_بارس_ينتيربولاتيد` | `curlylint.parse.interpolated` | دالة |
| `كورليلينت_تشيك_تشيك_رول` | `curlylint.check.check_rule` | دالة |
| `كورليلينت_تشيك_تشيك_فيليس` | `curlylint.check.check_files` | دالة |
| `كورليلينت_تشيك_تشيك_ملف` | `curlylint.check.check_file` | دالة |
| `كورليلينت_تشيك_نود_بويلد_تري` | `curlylint.check_node.build_tree` | دالة |
| `كورليلينت_تشيك_نود_تشيك_نود` | `curlylint.check_node.CheckNode` | دالة |
| `كورليلينت_تيمبلات_تاجس_بارام_تيمبلات_تاجس_بارام_نوع` | `curlylint.template_tags_param.TemplateTagsParamType` | دالة |
| `كورليلينت_تيمبلات_تاجس_بارام_تيمبلات_تاجس_بارام_نوع_كونفيرت` | `curlylint.template_tags_param.TemplateTagsParamType.convert` | دالة |
| `كورليلينت_رول_بارام_رول_بارام_نوع` | `curlylint.rule_param.RuleParamType` | دالة |
| `كورليلينت_رول_بارام_رول_بارام_نوع_كونفيرت` | `curlylint.rule_param.RuleParamType.convert` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_اريا_رول` | `curlylint.rules.aria_role.aria_role.aria_role` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول` | `curlylint.rules.aria_role.aria_role_test.TestRule` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_تيمبلات_ينتيربولاتيون` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_template_interpolation` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_رول_دويس_نوت_طابق_بروفيديد_خيارات` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_role_does_not_match_provided_options` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_رول_مطابقات_بروفيديد_خيارات` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_role_matches_provided_options` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_سينجل_كوتيس` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_single_quotes` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_فاليد_رول_بروفيديد` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_valid_role_provided` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_مولتيبل_اتريبوتيس` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_multiple_attributes` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_نو_كوتيس` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_no_quotes` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_تيست_ينفاليد_رول` | `curlylint.rules.aria_role.aria_role_test.TestRule.test_invalid_role` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_تيست_تيست_رول_رول` | `curlylint.rules.aria_role.aria_role_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_جد_رول_يرورس` | `curlylint.rules.aria_role.aria_role.find_role_errors` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive.tabindex_no_positive` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_تيست_بوسيتيف_قيم_ار_بروبليماتيك` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.test_positive_values_are_problematic` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_تيست_نو_تابينديكس_اتريبوت_–_ريلي_عند_ث_وردير_من_يليمينتس` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.test_no_tabindex_attribute_–_rely_on_the_order_of_elements` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_تيست_نوت_ريكومينديد_بوت_فاليد` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.test_not_recommended_but_valid` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_تيست_وس_1_وهير_ابروبريات_سو_يليمينتس_كان_بروجراماتيكالي_ريسيف_فوكوس` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.test_use_-1_where_appropriate,_so_elements_can_programmatically_receive_focus` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تيست_تيست_رول_رول` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_جد_فاليد` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive.find_valid` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_تيست_اس_ب_كان_بي_الويد` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.test_as_p_can_be_allowed` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_تيست_ديسالوس_اس_ب_تو` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.test_disallows_as_p_too` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_تيست_ديسالوس_اس_تابل` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.test_disallows_as_table` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_تيست_ديسالوس_اس_ول_تو` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.test_disallows_as_ul_too` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_تيست_ريندير_ا_سينجل_فيلد_مانوالي` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.test_render_a_single_field_manually` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_تيست_تيست_رول_رول` | `curlylint.rules.django_forms_rendering.django_forms_rendering_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_جد_فاليد` | `curlylint.rules.django_forms_rendering.django_forms_rendering.find_valid` | دالة |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج` | `curlylint.rules.django_forms_rendering.django_forms_rendering.django_forms_rendering` | دالة |
| `كورليلينت_روليس_رول_تيست_كاس_روليس_تيست_ميتا` | `curlylint.rules.rule_test_case.RulesTestMeta` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_دويس_نوت_وس_وسير_سكالابل_نو` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_does_not_use_user-scalable=no` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_ماكسيموم_سكال_ابوف_2_هل_الويد` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_maximum-scale_above_2_is_allowed` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_ماكسيموم_سكال_عند_2_هل_الويد` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_maximum-scale_at_2_is_allowed` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_ماكسيموم_سكال_ليس_ثان_2_عند_ونريلاتيد_ميتا` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_maximum-scale_less_than_2_on_unrelated_meta` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_ماكسيموم_سكال_ليس_ثان_2_هل_نوت_الويد` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_maximum-scale_less_than_2_is_not_allowed` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_وسير_كالابل_نو_عند_ونريلاتيد_ميتا` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_user-calable=no_on_unrelated_meta` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_تيست_وسير_كالابل_نو_هل_نوت_الويد` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.test_user-calable=no_is_not_allowed` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_تيست_تيست_رول_رول` | `curlylint.rules.meta_viewport.meta_viewport_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_جد_فاليد` | `curlylint.rules.meta_viewport.meta_viewport.find_valid` | دالة |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_ميتا_فيوبورت` | `curlylint.rules.meta_viewport.meta_viewport.meta_viewport` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_تيست_تيست_رول` | `curlylint.rules.no_autofocus.no_autofocus_test.TestRule` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_تيست_تيست_رول_تيست_اوتوفوكوس_بريسينت` | `curlylint.rules.no_autofocus.no_autofocus_test.TestRule.test_autofocus_present` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.no_autofocus.no_autofocus_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_تيست_تيست_رول_تيست_نو_اوتوفوكوس_اتريبوت` | `curlylint.rules.no_autofocus.no_autofocus_test.TestRule.test_no_autofocus_attribute` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_تيست_تيست_رول_رول` | `curlylint.rules.no_autofocus.no_autofocus_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_جد_فاليد` | `curlylint.rules.no_autofocus.no_autofocus.find_valid` | دالة |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_نو_اوتوفوكوس` | `curlylint.rules.no_autofocus.no_autofocus.no_autofocus` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_تشيك_لانج_هل_بريسينت` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_check_lang_is_present` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_تيمبلات_ينتيربولاتيون` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_template_interpolation` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_تيمبلات_ينتيربولاتيون_ويث_ا_ديفينيد_لانجواج` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_template_interpolation_with_a_defined_language` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_سينجل_كوتيس` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_single_quotes` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_كوريكت_لانجواج` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_correct_language` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_كوريكت_لانجواج_مولتيبل_خيارات` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_correct_language,_multiple_options` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_مولتيبل_اتريبوتيس` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_multiple_attributes` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_مولتيبل_اتريبوتيس_ميسينج` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_multiple_attributes,_missing` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_ميسينج` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_missing` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_نو_كوتيس` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_no_quotes` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_ورونج_لانجواج` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_wrong_language` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_تيست_ورونج_لانجواج_مولتيبل_خيارات` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.test_wrong_language,_multiple_options` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_تيست_تيست_رول_رول` | `curlylint.rules.html_has_lang.html_has_lang_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_جد_فاليد` | `curlylint.rules.html_has_lang.html_has_lang.find_valid` | دالة |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_هتمل_يملك_لانج` | `curlylint.rules.html_has_lang.html_has_lang.html_has_lang` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول` | `curlylint.rules.image_alt.image_alt_test.TestRule` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_تيست_تشيك_الت_هل_بريسينت` | `curlylint.rules.image_alt.image_alt_test.TestRule.test_check_alt_is_present` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_تيست_سكيبس` | `curlylint.rules.image_alt.image_alt_test.TestRule.test_skips` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_تيست_سوبورتس_تيمبلات_سينتاكس_اراوند_وثير_اتريبوتيس_57` | `curlylint.rules.image_alt.image_alt_test.TestRule.test_supports_template_syntax_around_other_attributes_(#57)` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_تيست_ميسينج` | `curlylint.rules.image_alt.image_alt_test.TestRule.test_missing` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_تيست_يمبتي_الت_هل_فين_تو` | `curlylint.rules.image_alt.image_alt_test.TestRule.test_empty_alt_is_fine_too` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_تيست_تيست_رول_رول` | `curlylint.rules.image_alt.image_alt_test.TestRule.rule` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_جد_فاليد` | `curlylint.rules.image_alt.image_alt.find_valid` | دالة |
| `كورليلينت_روليس_يماج_الت_يماج_الت_يماج_الت` | `curlylint.rules.image_alt.image_alt.image_alt` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_ترونكات` | `curlylint.rules.indent.indent.truncate` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_تشيك_تاب_فقط_يندينت` | `curlylint.rules.indent.indent.check_tab_only_indent` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_تشيك_سباك_فقط_يندينت` | `curlylint.rules.indent.indent.check_space_only_indent` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_تشيك_يندينتاتيون` | `curlylint.rules.indent.indent.check_indentation` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_جلب_سطر_بيجينينج` | `curlylint.rules.indent.indent.get_line_beginning` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_جلب_يندينت_ليفيل` | `curlylint.rules.indent.indent.get_indent_level` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_يحتوي_يكسكلوسيفيلي` | `curlylint.rules.indent.indent.contains_exclusively` | دالة |
| `كورليلينت_روليس_يندينت_يندينت_يندينت` | `curlylint.rules.indent.indent.indent` | دالة |
| `كورليلينت_ريبورت_ريبورت` | `curlylint.report.Report` | دالة |
| `كورليلينت_ريبورت_ريبورت_برينت_يسويس` | `curlylint.report.Report.print_issues` | دالة |
| `كورليلينت_ريبورت_ريبورت_مسار_يجنوريد` | `curlylint.report.Report.path_ignored` | دالة |
| `كورليلينت_فورماتيرس_جسون_فورمات_جسون` | `curlylint.formatters.json.format_json` | دالة |
| `كورليلينت_فورماتيرس_ستيليش_فورمات_ستيليش` | `curlylint.formatters.stylish.format_stylish` | دالة |
| `كورليلينت_فورماتيرس_كومباكت_فورمات_كومباكت` | `curlylint.formatters.compact.format_compact` | دالة |
| `كورليلينت_كلي_باتش_كليك` | `curlylint.cli.patch_click` | دالة |
| `كورليلينت_كلي_باتشيد_مين` | `curlylint.cli.patched_main` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI` | `curlylint.cli_test.TestCLI` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_تيمبلات_تاجس_فاليداتيون_فيل_نو_نيستينج` | `curlylint.cli_test.TestCLI.test_template_tags_validation_fail_no_nesting` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_تيمبلات_تاجس_كلي_كونفيجوريد` | `curlylint.cli_test.TestCLI.test_template_tags_cli_configured` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_تيمبلات_تاجس_كلي_ونكونفيجوريد_فيلس` | `curlylint.cli_test.TestCLI.test_template_tags_cli_unconfigured_fails` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_ستدين` | `curlylint.cli_test.TestCLI.test_stdin` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_ستدين_فيربوس` | `curlylint.cli_test.TestCLI.test_stdin_verbose` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_علم_هيلب` | `curlylint.cli_test.TestCLI.test_flag_help` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_تيست_نو_علم` | `curlylint.cli_test.TestCLI.test_no_flag` | دالة |
| `كورليلينت_كلي_تيست_تيست_CLI_ينفوك_كورليلينت` | `curlylint.cli_test.TestCLI.invoke_curlylint` | دالة |
| `كورليلينت_كلي_ري_كومبيل_ميب_فيربوس` | `curlylint.cli.re_compile_maybe_verbose` | دالة |
| `كورليلينت_كلي_مسار_يمبتي` | `curlylint.cli.path_empty` | دالة |
| `كورليلينت_لينت_بارس_ساورك` | `curlylint.lint.parse_source` | دالة |
| `كورليلينت_لينت_بارس_ملف` | `curlylint.lint.parse_file` | دالة |
| `كورليلينت_لينت_جلب_بارسي_خطأ_لوكاتيون` | `curlylint.lint.get_parsy_error_location` | دالة |
| `كورليلينت_لينت_لينت` | `curlylint.lint.lint` | دالة |
| `كورليلينت_لينت_لينت_واحد` | `curlylint.lint.lint_one` | دالة |
| `كورليلينت_ملف_ملف` | `curlylint.file.File` | دالة |
| `كورليلينت_وتيل_تيست_تيست_وتيل` | `curlylint.util_test.TestUtil` | دالة |
| `كورليلينت_وتيل_تيست_تيست_وتيل_تيست_سطّح` | `curlylint.util_test.TestUtil.test_flatten` | دالة |
| `كورليلينت_وتيل_سطّح` | `curlylint.util.flatten` | دالة |
| `كورليلينت_يسوي_تيست_تيست_يسوي` | `curlylint.issue_test.TestIssue` | دالة |
| `كورليلينت_يسوي_تيست_تيست_يسوي_تيست_فروم_است` | `curlylint.issue_test.TestIssue.test_from_ast` | دالة |
| `كورليلينت_يسوي_تيست_تيست_يسوي_تيست_فروم_قاموس` | `curlylint.issue_test.TestIssue.test_from_dict` | دالة |
| `كورليلينت_يسوي_يسوي` | `curlylint.issue.Issue` | دالة |
| `كورليلينت_يسوي_يسوي_فروم_است` | `curlylint.issue.Issue.from_ast` | دالة |
| `كورليلينت_يسوي_يسوي_فروم_قاموس` | `curlylint.issue.Issue.from_dict` | دالة |
| `كورليلينت_يسوي_يسوي_فروم_نود` | `curlylint.issue.Issue.from_node` | دالة |
| `كورليلينت_يسوي_يسوي_لوكاتيون` | `curlylint.issue.IssueLocation` | دالة |
| `كورليلينت_يسوي_يسوي_لوكاتيون_فروم_است` | `curlylint.issue.IssueLocation.from_ast` | دالة |
| `كورليلينت_روليس_اريا_رول_اريا_رول_ARIA_ROLE` | `curlylint.rules.aria_role.aria_role.ARIA_ROLE` | ثابت |
| `كورليلينت_روليس_تابينديكس_نو_بوسيتيف_تابينديكس_نو_بوسيتيف_تابينديكس_NO_بوسيتيف` | `curlylint.rules.tabindex_no_positive.tabindex_no_positive.TABINDEX_NO_POSITIVE` | ثابت |
| `كورليلينت_روليس_دجانجو_فورمس_رينديرينج_دجانجو_فورمس_رينديرينج_دجانجو_FORMS_رينديرينج` | `curlylint.rules.django_forms_rendering.django_forms_rendering.DJANGO_FORMS_RENDERING` | ثابت |
| `كورليلينت_روليس_ميتا_فيوبورت_ميتا_فيوبورت_META_فيوبورت` | `curlylint.rules.meta_viewport.meta_viewport.META_VIEWPORT` | ثابت |
| `كورليلينت_روليس_نو_اوتوفوكوس_نو_اوتوفوكوس_NO_اوتوفوكوس` | `curlylint.rules.no_autofocus.no_autofocus.NO_AUTOFOCUS` | ثابت |
| `كورليلينت_روليس_هتمل_يملك_لانج_هتمل_يملك_لانج_HTML_HAS_LANG` | `curlylint.rules.html_has_lang.html_has_lang.HTML_HAS_LANG` | ثابت |
| `كورليلينت_روليس_يماج_الت_يماج_الت_IMAGE_ALT` | `curlylint.rules.image_alt.image_alt.IMAGE_ALT` | ثابت |
| `كورليلينت_روليس_يندينت_يندينت_يندينت_2` | `curlylint.rules.indent.indent.INDENT` | ثابت |
| `كورليلينت_كلي_افتراضي_يكسكلوديس` | `curlylint.cli.DEFAULT_EXCLUDES` | ثابت |
| `كورليلينت_كلي_افتراضي_ينكلوديس` | `curlylint.cli.DEFAULT_INCLUDES` | ثابت |
