Last updated: 2026-12-01

# مكتبة parso للغة APL

محلل بايثون. كلمات عربية للغة APL تلف حزمة Python الحقيقية `parso`.

## التثبيت

```
عمار مكتبة تحميل parso
```

أو من داخل مشروعك:

```apl
استورد parso
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `parso`، فلازم تكون متسطبة:

```
pip install parso
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 229، الثوابت: 6).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بارسو_بارس` | `parso.parse` | دالة |
| `بارسو_بارسير_أساس_بارسير` | `parso.parser.BaseParser` | دالة |
| `بارسو_بارسير_أساس_بارسير_بارس` | `parso.parser.BaseParser.parse` | دالة |
| `بارسو_بارسير_أساس_بارسير_خطأ_ريكوفيري` | `parso.parser.BaseParser.error_recovery` | دالة |
| `بارسو_بارسير_أساس_بارسير_كونفيرت_ليف` | `parso.parser.BaseParser.convert_leaf` | دالة |
| `بارسو_بارسير_أساس_بارسير_كونفيرت_نود` | `parso.parser.BaseParser.convert_node` | دالة |
| `بارسو_بارسير_بارسير_سينتاكس_خطأ` | `parso.parser.ParserSyntaxError` | دالة |
| `بارسو_بارسير_ستاك` | `parso.parser.Stack` | دالة |
| `بارسو_بارسير_ستاك_نود` | `parso.parser.StackNode` | دالة |
| `بارسو_بارسير_ينتيرنال_بارس_خطأ` | `parso.parser.InternalParseError` | دالة |
| `بارسو_بجين_2_جرامار_بارسير_NFA_ارك` | `parso.pgen2.grammar_parser.NFAArc` | دالة |
| `بارسو_بجين_2_جرامار_بارسير_NFA_حالة` | `parso.pgen2.grammar_parser.NFAState` | دالة |
| `بارسو_بجين_2_جرامار_بارسير_NFA_حالة_أضف_ارك` | `parso.pgen2.grammar_parser.NFAState.add_arc` | دالة |
| `بارسو_بجين_2_جرامار_بارسير_جرامار_بارسير` | `parso.pgen2.grammar_parser.GrammarParser` | دالة |
| `بارسو_بجين_2_جرامار_بارسير_جرامار_بارسير_بارس` | `parso.pgen2.grammar_parser.GrammarParser.parse` | دالة |
| `بارسو_بجين_2_جينيراتور_DFA_بلان` | `parso.pgen2.generator.DFAPlan` | دالة |
| `بارسو_بجين_2_جينيراتور_DFA_حالة` | `parso.pgen2.generator.DFAState` | دالة |
| `بارسو_بجين_2_جينيراتور_DFA_حالة_أضف_ارك` | `parso.pgen2.generator.DFAState.add_arc` | دالة |
| `بارسو_بجين_2_جينيراتور_DFA_حالة_ونيفيستات` | `parso.pgen2.generator.DFAState.unifystate` | دالة |
| `بارسو_بجين_2_جينيراتور_جرامار` | `parso.pgen2.generator.Grammar` | دالة |
| `بارسو_بجين_2_جينيراتور_جينيرات_جرامار` | `parso.pgen2.generator.generate_grammar` | دالة |
| `بارسو_بجين_2_جينيراتور_ريسيرفيد_نص` | `parso.pgen2.generator.ReservedString` | دالة |
| `بارسو_بيثون_بارسير_بارسير` | `parso.python.parser.Parser` | دالة |
| `بارسو_بيثون_بارسير_بارسير_بارس` | `parso.python.parser.Parser.parse` | دالة |
| `بارسو_بيثون_بارسير_بارسير_خطأ_ريكوفيري` | `parso.python.parser.Parser.error_recovery` | دالة |
| `بارسو_بيثون_بارسير_بارسير_كونفيرت_ليف` | `parso.python.parser.Parser.convert_leaf` | دالة |
| `بارسو_بيثون_بارسير_بارسير_كونفيرت_نود` | `parso.python.parser.Parser.convert_node` | دالة |
| `بارسو_بيثون_بريفيكس_بريفيكس_جزء` | `parso.python.prefix.PrefixPart` | دالة |
| `بارسو_بيثون_بريفيكس_بريفيكس_جزء_إنشاء_سباسينج_جزء` | `parso.python.prefix.PrefixPart.create_spacing_part` | دالة |
| `بارسو_بيثون_بريفيكس_بريفيكس_جزء_سيرتش_انسيستور` | `parso.python.prefix.PrefixPart.search_ancestor` | دالة |
| `بارسو_بيثون_بريفيكس_قسّم_بريفيكس` | `parso.python.prefix.split_prefix` | دالة |
| `بارسو_بيثون_بيب_8_PEP_8_نورماليزير` | `parso.python.pep8.PEP8Normalizer` | دالة |
| `بارسو_بيثون_بيب_8_PEP_8_نورماليزير_أضف_يسوي` | `parso.python.pep8.PEP8Normalizer.add_issue` | دالة |
| `بارسو_بيثون_بيب_8_PEP_8_نورماليزير_إعداد` | `parso.python.pep8.PEP8NormalizerConfig` | دالة |
| `بارسو_بيثون_بيب_8_PEP_8_نورماليزير_فيسيت_ليف` | `parso.python.pep8.PEP8Normalizer.visit_leaf` | دالة |
| `بارسو_بيثون_بيب_8_PEP_8_نورماليزير_فيسيت_نود` | `parso.python.pep8.PEP8Normalizer.visit_node` | دالة |
| `بارسو_بيثون_بيب_8_باكسلاش_نود` | `parso.python.pep8.BackslashNode` | دالة |
| `بارسو_بيثون_بيب_8_براكيت_نود` | `parso.python.pep8.BracketNode` | دالة |
| `بارسو_بيثون_بيب_8_بلانك_سطر_عند_نهاية` | `parso.python.pep8.BlankLineAtEnd` | دالة |
| `بارسو_بيثون_بيب_8_بلانك_سطر_عند_نهاية_هل_يسوي` | `parso.python.pep8.BlankLineAtEnd.is_issue` | دالة |
| `بارسو_بيثون_بيب_8_يمبليسيت_نود` | `parso.python.pep8.ImplicitNode` | دالة |
| `بارسو_بيثون_بيب_8_يندينتاتيون_أنواع` | `parso.python.pep8.IndentationTypes` | دالة |
| `بارسو_بيثون_بيب_8_يندينتاتيون_نود` | `parso.python.pep8.IndentationNode` | دالة |
| `بارسو_بيثون_بيب_8_يندينتاتيون_نود_جلب_لاتيست_سويت_نود` | `parso.python.pep8.IndentationNode.get_latest_suite_node` | دالة |
| `بارسو_بيثون_تري_F_نص_بدء` | `parso.python.tree.FStringStart` | دالة |
| `بارسو_بيثون_تري_F_نص_نص` | `parso.python.tree.FStringString` | دالة |
| `بارسو_بيثون_تري_F_نص_نهاية` | `parso.python.tree.FStringEnd` | دالة |
| `بارسو_بيثون_تري_اسم` | `parso.python.tree.Name` | دالة |
| `بارسو_بيثون_تري_اسم_جلب_ديفينيتيون` | `parso.python.tree.Name.get_definition` | دالة |
| `بارسو_بيثون_تري_اسم_هل_ديفينيتيون` | `parso.python.tree.Name.is_definition` | دالة |
| `بارسو_بيثون_تري_اسيرت_ستمت` | `parso.python.tree.AssertStmt` | دالة |
| `بارسو_بيثون_تري_بارام` | `parso.python.tree.Param` | دالة |
| `بارسو_بيثون_تري_بارام_جلب_بارينت_فونكتيون` | `parso.python.tree.Param.get_parent_function` | دالة |
| `بارسو_بيثون_تري_بارام_جلب_ديفينيد_ناميس` | `parso.python.tree.Param.get_defined_names` | دالة |
| `بارسو_بيثون_تري_بارام_جلب_كود` | `parso.python.tree.Param.get_code` | دالة |
| `بارسو_بيثون_تري_بيثون_أساس_نود` | `parso.python.tree.PythonBaseNode` | دالة |
| `بارسو_بيثون_تري_بيثون_خطأ_ليف` | `parso.python.tree.PythonErrorLeaf` | دالة |
| `بارسو_بيثون_تري_بيثون_خطأ_نود` | `parso.python.tree.PythonErrorNode` | دالة |
| `بارسو_بيثون_تري_بيثون_ليف` | `parso.python.tree.PythonLeaf` | دالة |
| `بارسو_بيثون_تري_بيثون_ليف_جلب_بدء_بوس_من_بريفيكس` | `parso.python.tree.PythonLeaf.get_start_pos_of_prefix` | دالة |
| `بارسو_بيثون_تري_بيثون_ميكسين` | `parso.python.tree.PythonMixin` | دالة |
| `بارسو_بيثون_تري_بيثون_ميكسين_جلب_اسم_من_بوسيتيون` | `parso.python.tree.PythonMixin.get_name_of_position` | دالة |
| `بارسو_بيثون_تري_بيثون_نود` | `parso.python.tree.PythonNode` | دالة |
| `بارسو_بيثون_تري_تري_ستمت` | `parso.python.tree.TryStmt` | دالة |
| `بارسو_بيثون_تري_تري_ستمت_جلب_يكسيبت_كلاوس_تيستس` | `parso.python.tree.TryStmt.get_except_clause_tests` | دالة |
| `بارسو_بيثون_تري_تزامن_كومب_فور` | `parso.python.tree.SyncCompFor` | دالة |
| `بارسو_بيثون_تري_تزامن_كومب_فور_جلب_ديفينيد_ناميس` | `parso.python.tree.SyncCompFor.get_defined_names` | دالة |
| `بارسو_بيثون_تري_جلوبال_ستمت` | `parso.python.tree.GlobalStmt` | دالة |
| `بارسو_بيثون_تري_جلوبال_ستمت_جلب_جلوبال_ناميس` | `parso.python.tree.GlobalStmt.get_global_names` | دالة |
| `بارسو_بيثون_تري_دوكسترينج_ميكسين` | `parso.python.tree.DocstringMixin` | دالة |
| `بارسو_بيثون_تري_دوكسترينج_ميكسين_جلب_دوك_نود` | `parso.python.tree.DocstringMixin.get_doc_node` | دالة |
| `بارسو_بيثون_تري_رقم` | `parso.python.tree.Number` | دالة |
| `بارسو_بيثون_تري_ريتورن_ستمت` | `parso.python.tree.ReturnStmt` | دالة |
| `بارسو_بيثون_تري_سكوب` | `parso.python.tree.Scope` | دالة |
| `بارسو_بيثون_تري_سكوب_تكرار_فونكديفس` | `parso.python.tree.Scope.iter_funcdefs` | دالة |
| `بارسو_بيثون_تري_سكوب_تكرار_كلاسديفس` | `parso.python.tree.Scope.iter_classdefs` | دالة |
| `بارسو_بيثون_تري_سكوب_تكرار_يمبورتس` | `parso.python.tree.Scope.iter_imports` | دالة |
| `بارسو_بيثون_تري_سكوب_جلب_سويت` | `parso.python.tree.Scope.get_suite` | دالة |
| `بارسو_بيثون_تري_فلو` | `parso.python.tree.Flow` | دالة |
| `بارسو_بيثون_تري_فور_ستمت` | `parso.python.tree.ForStmt` | دالة |
| `بارسو_بيثون_تري_فور_ستمت_جلب_تيستليست` | `parso.python.tree.ForStmt.get_testlist` | دالة |
| `بارسو_بيثون_تري_فور_ستمت_جلب_ديفينيد_ناميس` | `parso.python.tree.ForStmt.get_defined_names` | دالة |
| `بارسو_بيثون_تري_فونكتيون` | `parso.python.tree.Function` | دالة |
| `بارسو_بيثون_تري_فونكتيون_تكرار_ريتورن_ستمتس` | `parso.python.tree.Function.iter_return_stmts` | دالة |
| `بارسو_بيثون_تري_فونكتيون_تكرار_ريس_ستمتس` | `parso.python.tree.Function.iter_raise_stmts` | دالة |
| `بارسو_بيثون_تري_فونكتيون_تكرار_يلد_يكسبرس` | `parso.python.tree.Function.iter_yield_exprs` | دالة |
| `بارسو_بيثون_تري_فونكتيون_جلب_بارامس` | `parso.python.tree.Function.get_params` | دالة |
| `بارسو_بيثون_تري_فونكتيون_هل_جينيراتور` | `parso.python.tree.Function.is_generator` | دالة |
| `بارسو_بيثون_تري_كلاس` | `parso.python.tree.Class` | دالة |
| `بارسو_بيثون_تري_كلاس_جلب_سوبير_ارجليست` | `parso.python.tree.Class.get_super_arglist` | دالة |
| `بارسو_بيثون_تري_كلاس_ور_فونك` | `parso.python.tree.ClassOrFunc` | دالة |
| `بارسو_بيثون_تري_كلاس_ور_فونك_جلب_ديكوراتورس` | `parso.python.tree.ClassOrFunc.get_decorators` | دالة |
| `بارسو_بيثون_تري_كيورد` | `parso.python.tree.Keyword` | دالة |
| `بارسو_بيثون_تري_كيورد_ستاتيمينت` | `parso.python.tree.KeywordStatement` | دالة |
| `بارسو_بيثون_تري_كيورد_ستاتيمينت_جلب_ديفينيد_ناميس` | `parso.python.tree.KeywordStatement.get_defined_names` | دالة |
| `بارسو_بيثون_تري_لامبدا` | `parso.python.tree.Lambda` | دالة |
| `بارسو_بيثون_تري_ليتيرال` | `parso.python.tree.Literal` | دالة |
| `بارسو_بيثون_تري_مزخرف` | `parso.python.tree.Decorator` | دالة |
| `بارسو_بيثون_تري_مودول` | `parso.python.tree.Module` | دالة |
| `بارسو_بيثون_تري_مودول_جلب_وسيد_ناميس` | `parso.python.tree.Module.get_used_names` | دالة |
| `بارسو_بيثون_تري_ناميد_يكسبر` | `parso.python.tree.NamedExpr` | دالة |
| `بارسو_بيثون_تري_ناميد_يكسبر_جلب_ديفينيد_ناميس` | `parso.python.tree.NamedExpr.get_defined_names` | دالة |
| `بارسو_بيثون_تري_نص` | `parso.python.tree.String` | دالة |
| `بارسو_بيثون_تري_نهاية_ماركير` | `parso.python.tree.EndMarker` | دالة |
| `بارسو_بيثون_تري_نيولين` | `parso.python.tree.Newline` | دالة |
| `بارسو_بيثون_تري_وبيراتور` | `parso.python.tree.Operator` | دالة |
| `بارسو_بيثون_تري_وسيد_ناميس_مابينج` | `parso.python.tree.UsedNamesMapping` | دالة |
| `بارسو_بيثون_تري_وهيل_ستمت` | `parso.python.tree.WhileStmt` | دالة |
| `بارسو_بيثون_تري_ويث_ستمت` | `parso.python.tree.WithStmt` | دالة |
| `بارسو_بيثون_تري_ويث_ستمت_جلب_تيست_نود_فروم_اسم` | `parso.python.tree.WithStmt.get_test_node_from_name` | دالة |
| `بارسو_بيثون_تري_ويث_ستمت_جلب_ديفينيد_ناميس` | `parso.python.tree.WithStmt.get_defined_names` | دالة |
| `بارسو_بيثون_تري_يف_ستمت` | `parso.python.tree.IfStmt` | دالة |
| `بارسو_بيثون_تري_يف_ستمت_جلب_تيست_نوديس` | `parso.python.tree.IfStmt.get_test_nodes` | دالة |
| `بارسو_بيثون_تري_يف_ستمت_جلب_كوريسبوندينج_تيست_نود` | `parso.python.tree.IfStmt.get_corresponding_test_node` | دالة |
| `بارسو_بيثون_تري_يف_ستمت_هل_نود_بعد_يلس` | `parso.python.tree.IfStmt.is_node_after_else` | دالة |
| `بارسو_بيثون_تري_يكسبر_ستمت` | `parso.python.tree.ExprStmt` | دالة |
| `بارسو_بيثون_تري_يكسبر_ستمت_جلب_ديفينيد_ناميس` | `parso.python.tree.ExprStmt.get_defined_names` | دالة |
| `بارسو_بيثون_تري_يكسبر_ستمت_جلب_رهس` | `parso.python.tree.ExprStmt.get_rhs` | دالة |
| `بارسو_بيثون_تري_يكسبر_ستمت_يلد_وبيراتورس` | `parso.python.tree.ExprStmt.yield_operators` | دالة |
| `بارسو_بيثون_تري_يلد_يكسبر` | `parso.python.tree.YieldExpr` | دالة |
| `بارسو_بيثون_تري_يمبورت` | `parso.python.tree.Import` | دالة |
| `بارسو_بيثون_تري_يمبورت_اسم` | `parso.python.tree.ImportName` | دالة |
| `بارسو_بيثون_تري_يمبورت_اسم_جلب_باثس` | `parso.python.tree.ImportName.get_paths` | دالة |
| `بارسو_بيثون_تري_يمبورت_اسم_جلب_ديفينيد_ناميس` | `parso.python.tree.ImportName.get_defined_names` | دالة |
| `بارسو_بيثون_تري_يمبورت_اسم_هل_نيستيد` | `parso.python.tree.ImportName.is_nested` | دالة |
| `بارسو_بيثون_تري_يمبورت_جلب_ديفينيد_ناميس` | `parso.python.tree.Import.get_defined_names` | دالة |
| `بارسو_بيثون_تري_يمبورت_جلب_مسار_فور_اسم` | `parso.python.tree.Import.get_path_for_name` | دالة |
| `بارسو_بيثون_تري_يمبورت_فروم` | `parso.python.tree.ImportFrom` | دالة |
| `بارسو_بيثون_تري_يمبورت_فروم_جلب_باثس` | `parso.python.tree.ImportFrom.get_paths` | دالة |
| `بارسو_بيثون_تري_يمبورت_فروم_جلب_ديفينيد_ناميس` | `parso.python.tree.ImportFrom.get_defined_names` | دالة |
| `بارسو_بيثون_تري_يمبورت_فروم_جلب_فروم_ناميس` | `parso.python.tree.ImportFrom.get_from_names` | دالة |
| `بارسو_بيثون_تري_يمبورت_هل_ستار_يمبورت` | `parso.python.tree.Import.is_star_import` | دالة |
| `بارسو_بيثون_تري_يمبورت_هل_نيستيد` | `parso.python.tree.Import.is_nested` | دالة |
| `بارسو_بيثون_توكين_بيثون_توكين_أنواع` | `parso.python.token.PythonTokenTypes` | دالة |
| `بارسو_بيثون_توكين_توكين_نوع` | `parso.python.token.TokenType` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود` | `parso.python.tokenize.FStringNode` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود_أغلق_بارينثيسيس` | `parso.python.tokenize.FStringNode.close_parentheses` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود_افتح_بارينثيسيس` | `parso.python.tokenize.FStringNode.open_parentheses` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود_الو_مولتيلين` | `parso.python.tokenize.FStringNode.allow_multiline` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود_هل_ين_فورمات_سبيك` | `parso.python.tokenize.FStringNode.is_in_format_spec` | دالة |
| `بارسو_بيثون_توكينيز_F_نص_نود_هل_ين_يكسبر` | `parso.python.tokenize.FStringNode.is_in_expr` | دالة |
| `بارسو_بيثون_توكينيز_بيثون_توكين` | `parso.python.tokenize.PythonToken` | دالة |
| `بارسو_بيثون_توكينيز_توكين` | `parso.python.tokenize.Token` | دالة |
| `بارسو_بيثون_توكينيز_توكين_كوليكتيون` | `parso.python.tokenize.TokenCollection` | دالة |
| `بارسو_بيثون_توكينيز_توكينيز` | `parso.python.tokenize.tokenize` | دالة |
| `بارسو_بيثون_توكينيز_توكينيز_أسطر` | `parso.python.tokenize.tokenize_lines` | دالة |
| `بارسو_بيثون_توكينيز_جمّع` | `parso.python.tokenize.group` | دالة |
| `بارسو_بيثون_توكينيز_ميب` | `parso.python.tokenize.maybe` | دالة |
| `بارسو_بيثون_ديف_ديف_بارسير` | `parso.python.diff.DiffParser` | دالة |
| `بارسو_بيثون_ديف_ديف_بارسير_حدّث` | `parso.python.diff.DiffParser.update` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير` | `parso.python.errors.ErrorFinder` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_أضف_يسوي` | `parso.python.errors.ErrorFinder.add_issue` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_إعداد` | `parso.python.errors.ErrorFinderConfig` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_فيسيت` | `parso.python.errors.ErrorFinder.visit` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_فيسيت_ليف` | `parso.python.errors.ErrorFinder.visit_leaf` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_فيسيت_نود` | `parso.python.errors.ErrorFinder.visit_node` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_فيناليز` | `parso.python.errors.ErrorFinder.finalize` | دالة |
| `بارسو_بيثون_يرورس_خطأ_فيندير_ينيتياليز` | `parso.python.errors.ErrorFinder.initialize` | دالة |
| `بارسو_بيثون_يرورس_سينتاكس_رول` | `parso.python.errors.SyntaxRule` | دالة |
| `بارسو_بيثون_يرورس_يندينتاتيون_رول` | `parso.python.errors.IndentationRule` | دالة |
| `بارسو_تري_أساس_نود` | `parso.tree.BaseNode` | دالة |
| `بارسو_تري_أساس_نود_جلب_آخر_ليف` | `parso.tree.BaseNode.get_last_leaf` | دالة |
| `بارسو_تري_أساس_نود_جلب_أول_ليف` | `parso.tree.BaseNode.get_first_leaf` | دالة |
| `بارسو_تري_أساس_نود_جلب_بدء_بوس_من_بريفيكس` | `parso.tree.BaseNode.get_start_pos_of_prefix` | دالة |
| `بارسو_تري_أساس_نود_جلب_كود` | `parso.tree.BaseNode.get_code` | دالة |
| `بارسو_تري_أساس_نود_جلب_ليف_فور_بوسيتيون` | `parso.tree.BaseNode.get_leaf_for_position` | دالة |
| `بارسو_تري_تيبيد_ليف` | `parso.tree.TypedLeaf` | دالة |
| `بارسو_تري_خطأ_ليف` | `parso.tree.ErrorLeaf` | دالة |
| `بارسو_تري_خطأ_نود` | `parso.tree.ErrorNode` | دالة |
| `بارسو_تري_سيرتش_انسيستور` | `parso.tree.search_ancestor` | دالة |
| `بارسو_تري_ليف` | `parso.tree.Leaf` | دالة |
| `بارسو_تري_ليف_جلب_آخر_ليف` | `parso.tree.Leaf.get_last_leaf` | دالة |
| `بارسو_تري_ليف_جلب_أول_ليف` | `parso.tree.Leaf.get_first_leaf` | دالة |
| `بارسو_تري_ليف_جلب_بدء_بوس_من_بريفيكس` | `parso.tree.Leaf.get_start_pos_of_prefix` | دالة |
| `بارسو_تري_ليف_جلب_كود` | `parso.tree.Leaf.get_code` | دالة |
| `بارسو_تري_نود` | `parso.tree.Node` | دالة |
| `بارسو_تري_نود_ور_ليف` | `parso.tree.NodeOrLeaf` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_آخر_ليف` | `parso.tree.NodeOrLeaf.get_last_leaf` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_أول_ليف` | `parso.tree.NodeOrLeaf.get_first_leaf` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_التالي_سيبلينج` | `parso.tree.NodeOrLeaf.get_next_sibling` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_التالي_ليف` | `parso.tree.NodeOrLeaf.get_next_leaf` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_بدء_بوس_من_بريفيكس` | `parso.tree.NodeOrLeaf.get_start_pos_of_prefix` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_بريفياوس_سيبلينج` | `parso.tree.NodeOrLeaf.get_previous_sibling` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_بريفياوس_ليف` | `parso.tree.NodeOrLeaf.get_previous_leaf` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_روت_نود` | `parso.tree.NodeOrLeaf.get_root_node` | دالة |
| `بارسو_تري_نود_ور_ليف_جلب_كود` | `parso.tree.NodeOrLeaf.get_code` | دالة |
| `بارسو_تري_نود_ور_ليف_سيرتش_انسيستور` | `parso.tree.NodeOrLeaf.search_ancestor` | دالة |
| `بارسو_تري_نود_ور_ليف_فرّغ` | `parso.tree.NodeOrLeaf.dump` | دالة |
| `بارسو_جرامار_بيثون_جرامار` | `parso.grammar.PythonGrammar` | دالة |
| `بارسو_جرامار_جرامار` | `parso.grammar.Grammar` | دالة |
| `بارسو_جرامار_جرامار_بارس` | `parso.grammar.Grammar.parse` | دالة |
| `بارسو_جرامار_جرامار_تكرار_يرورس` | `parso.grammar.Grammar.iter_errors` | دالة |
| `بارسو_جرامار_جرامار_ريفاكتور` | `parso.grammar.Grammar.refactor` | دالة |
| `بارسو_جرامار_حمّل_جرامار` | `parso.grammar.load_grammar` | دالة |
| `بارسو_ذاكرة_مؤقتة_امسح_ذاكرة_مؤقتة` | `parso.cache.clear_cache` | دالة |
| `بارسو_ذاكرة_مؤقتة_امسح_يناكتيف_ذاكرة_مؤقتة` | `parso.cache.clear_inactive_cache` | دالة |
| `بارسو_ذاكرة_مؤقتة_تري_إلى_ساف_مودول` | `parso.cache.try_to_save_module` | دالة |
| `بارسو_ذاكرة_مؤقتة_حمّل_مودول` | `parso.cache.load_module` | دالة |
| `بارسو_ملف_يو_كنون_كونتينت_ملف_IO` | `parso.file_io.KnownContentFileIO` | دالة |
| `بارسو_ملف_يو_كنون_كونتينت_ملف_IO_اقرأ` | `parso.file_io.KnownContentFileIO.read` | دالة |
| `بارسو_ملف_يو_ملف_IO` | `parso.file_io.FileIO` | دالة |
| `بارسو_ملف_يو_ملف_IO_اقرأ` | `parso.file_io.FileIO.read` | دالة |
| `بارسو_ملف_يو_ملف_IO_جلب_آخر_موديفيد` | `parso.file_io.FileIO.get_last_modified` | دالة |
| `بارسو_نورماليزير_رول` | `parso.normalizer.Rule` | دالة |
| `بارسو_نورماليزير_رول_أضف_يسوي` | `parso.normalizer.Rule.add_issue` | دالة |
| `بارسو_نورماليزير_رول_جلب_نود` | `parso.normalizer.Rule.get_node` | دالة |
| `بارسو_نورماليزير_رول_فيد_نود` | `parso.normalizer.Rule.feed_node` | دالة |
| `بارسو_نورماليزير_رول_هل_يسوي` | `parso.normalizer.Rule.is_issue` | دالة |
| `بارسو_نورماليزير_ريفاكتورينج_نورماليزير` | `parso.normalizer.RefactoringNormalizer` | دالة |
| `بارسو_نورماليزير_ريفاكتورينج_نورماليزير_فيسيت` | `parso.normalizer.RefactoringNormalizer.visit` | دالة |
| `بارسو_نورماليزير_ريفاكتورينج_نورماليزير_فيسيت_ليف` | `parso.normalizer.RefactoringNormalizer.visit_leaf` | دالة |
| `بارسو_نورماليزير_نورماليزير` | `parso.normalizer.Normalizer` | دالة |
| `بارسو_نورماليزير_نورماليزير_أضف_يسوي` | `parso.normalizer.Normalizer.add_issue` | دالة |
| `بارسو_نورماليزير_نورماليزير_إعداد` | `parso.normalizer.NormalizerConfig` | دالة |
| `بارسو_نورماليزير_نورماليزير_إعداد_إنشاء_نورماليزير` | `parso.normalizer.NormalizerConfig.create_normalizer` | دالة |
| `بارسو_نورماليزير_نورماليزير_ريجيستير_رول` | `parso.normalizer.Normalizer.register_rule` | دالة |
| `بارسو_نورماليزير_نورماليزير_فيسيت` | `parso.normalizer.Normalizer.visit` | دالة |
| `بارسو_نورماليزير_نورماليزير_فيسيت_ليف` | `parso.normalizer.Normalizer.visit_leaf` | دالة |
| `بارسو_نورماليزير_نورماليزير_فيسيت_نود` | `parso.normalizer.Normalizer.visit_node` | دالة |
| `بارسو_نورماليزير_نورماليزير_فيناليز` | `parso.normalizer.Normalizer.finalize` | دالة |
| `بارسو_نورماليزير_نورماليزير_والك` | `parso.normalizer.Normalizer.walk` | دالة |
| `بارسو_نورماليزير_نورماليزير_ينيتياليز` | `parso.normalizer.Normalizer.initialize` | دالة |
| `بارسو_نورماليزير_يسوي` | `parso.normalizer.Issue` | دالة |
| `بارسو_وتيلس_بارس_فيرسيون_نص` | `parso.utils.parse_version_string` | دالة |
| `بارسو_وتيلس_بيثون_بايتات_إلى_ونيكود` | `parso.utils.python_bytes_to_unicode` | دالة |
| `بارسو_وتيلس_بيثون_فيرسيون_معلومات` | `parso.utils.PythonVersionInfo` | دالة |
| `بارسو_وتيلس_فيرسيون` | `parso.utils.Version` | دالة |
| `بارسو_وتيلس_فيرسيون_معلومات` | `parso.utils.version_info` | دالة |
| `بارسو_وتيلس_قسّم_أسطر` | `parso.utils.split_lines` | دالة |
| `بارسو_بيثون_بريفيكس_BOM_UTF8` | `parso.python.prefix.BOM_UTF8` | ثابت |
| `بارسو_بيثون_توكينيز_BOM_UTF8` | `parso.python.tokenize.BOM_UTF8` | ثابت |
| `بارسو_بيثون_توكينيز_BOM_UTF8_نص` | `parso.python.tokenize.BOM_UTF8_STRING` | ثابت |
| `بارسو_بيثون_توكينيز_MAX_ونيكود` | `parso.python.tokenize.MAX_UNICODE` | ثابت |
| `بارسو_بيثون_ديف_BOM_UTF8_نص` | `parso.python.diff.BOM_UTF8_STRING` | ثابت |
| `بارسو_بيثون_ديف_DEBUG_DIFF_بارسير` | `parso.python.diff.DEBUG_DIFF_PARSER` | ثابت |
