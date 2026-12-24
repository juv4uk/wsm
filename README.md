<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# WSM

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

WSM — незалежний дослідницький проєкт.

**Місце в екосистемі:** орган «Насіння й досліди» — дослідження вихідних підстав обчислення, а не готової реалізації.

**Стик із [wsm-os](https://github.com/juv4uk/wsm-os):** сусідній проєкт перевіряє на реальному залізі лише можливості, уже сформульовані в WSM. Його відповідь — чи можна реалізувати потрібну можливість і якою ціною; апаратна наявність функції сама по собі не стає семантикою WSM. Технічні проби й сирі докази живуть у `wsm-os`, а тут залишаються висновки, що обмежують дизайн ([стан передачі](research/handoff-state.md)).

Він не починається з Lisp, Rust, готової віртуальної машини,
Boolean-моделі, системи типів чи заздалегідь визначеної математики.

Стартова точка:

()

Жодного змісту `()` не приписується, окрім самої присутності.

Перший дослідницький горизонт — математика:

() → ? → математика

Шлях між ними не визначений заздалегідь.
Кожне введене розрізнення має бути обґрунтоване, а не успадковане.

WSM призначений бути фізично реалізованим на реальному залізі.
Assembly використовується як дослідницький інструмент для розуміння
можливостей і меж машини.

Довгостроковий експериментальний свідок:

() → ... → математика → 2 + 2 = 4 → t

---

## Дослідження

Тринадцять записів шляху від `()` — разом зі спростованими здогадами:

- [Кандидат на перший крок: `()` → branch](research/first-step-candidate.md)
- [`()` — це відсутність твердження, а не відсутність стану](research/unclaimed-state-not-void.md)
- [Розрізнення під ударом: можливе коло з множинністю](research/distinction-attacked.md)
- [Три відношення: requires, equivalent, co-primitive](research/three-relations-formalized.md)
- [Дві здогадки про шлях до математики](research/hypothesis-a-repetition.md)
- [Зверху вниз: від наявної математики до `()`](research/top-down-from-mathematics.md)
- [Прогалина спостерігача](research/the-observer-gap.md)
- [Походження замість виведення](research/provenance-foundation.md)
- [Фізичні сталі як дане](research/physical-constants-as-given.md)
- [Стала тонкої структури α](research/fine-structure-constant-alpha.md)
- [Чи може машина відкрити власні сталі](research/hardware-native-constants.md)
- [Що залізо дає на самому початку](research/boot-time-extraction-attacked.md)
- [Межі, у яких стоїть WSM](research/handoff-state.md)

## WSM (English)

WSM is an independent research project.

**Place in the ecosystem:** the Seed and Experiments organ — research into the foundations of computation, not a predefined implementation.

**Connection to [wsm-os](https://github.com/juv4uk/wsm-os):** the sibling project tests on real hardware only capabilities already formulated by WSM. It reports whether a requested capability can be implemented and at what cost; a hardware feature does not become WSM semantics merely because it exists. Hardware probes and raw evidence live in `wsm-os`; this repository keeps the conclusions that constrain WSM's design ([handoff state](research/handoff-state.md)).

It does not begin from Lisp, Rust, an existing virtual machine,
a Boolean model, a type system, or a predefined mathematics.

The starting point is `()`. No meaning is assigned to it beyond its
presence.

The first research horizon: `() → ? → mathematics`. The path between
them is not predefined; every introduced distinction must be justified,
not inherited.

WSM is intended to be physically realizable on real hardware. Assembly
is a research instrument for understanding the machine's capabilities
and limits, not a foundation.

Long-term experimental witness: `() → ... → mathematics → 2 + 2 = 4 → t`.

## Права та ВОЛЬНОСТІ

**Авторство.** Авторська робота в цьому репозиторії є виключно роботою AHAPXICT. Автор не дозволяє применшувати його внесок у розвиток наук і технологій або приписувати його роботу машині чи іншій людині.

**Authorship.** The authored work in this repository is solely the work of AHAPXICT. The author does not permit belittling this contribution to science and technology, or attributing the work to a machine or to another person.

Канонічний текст у [LICENSE](LICENSE) — п'ять положень ВОЛЬНОСТЕЙ. Він визначає принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Авторська робота власника — під ВОЛЬНОСТЯМИ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження. Кореневий LICENSE визначає дію ВОЛЬНОСТЕЙ лише для авторського обсягу; він не перелицензовує автоматично upstream, форки, імпортовані дерева, бібліотеки, SDK, дані чи інші сторонні матеріали.

Переваги ВОЛЬНОСТЕЙ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Усе сказано в самому LICENSE; не приписуйте йому положень, яких у ньому немає.

Повна політика для агентів про авторську роботу власника й чужі твори: [LICENSING-POLICY.md](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).

Невідоме походження або право — `BLOCKED / ASK-OWNER`; не копіюй, не коміть і не публікуй до рішення власника.

Історичні машинні записи авторства та співавторства в Git зафіксовані в [реєстрі корекцій атрибуції](https://github.com/juv4uk/pravda/blob/master/docs/AUTHORSHIP-CORRECTIONS-2026-12-23.md); ці записи не визнаються людським авторством.
