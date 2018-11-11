# Requests - заяви абітурієнтів

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Year</td>
    <td>int</td>
    <td>Рік, коли абітурієнт подав заяву</td>
  </tr>
  <tr>
    <td>Name_id</td>
    <td>str</td>
    <td>1st letter from student name + surname.
Це поле, яке дозволяє поєднати старі дані з більш новими. Наприклад, у 2014 році при вступі вказували ім’я повністю, у 2018 - лише ініціали.</td>
  </tr>
  <tr>
    <td>Ranking</td>
    <td>int</td>
    <td>Пріоритет заявки, лише для нових даних (2017 рік і пізніше)</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>str</td>
    <td>Ім’я абітурієнта (якщо присутнє)</td>
  </tr>
  <tr>
    <td>Surname</td>
    <td>str</td>
    <td>Прізвище абітурієнта (якщо присутнє)</td>
  </tr>
  <tr>
    <td>Given_name</td>
    <td>str</td>
    <td>По батькові абітурієнта (якщо присутнє)</td>
  </tr>
  <tr>
    <td>Univ_id</td>
    <td>int</td>
    <td>Унікальний номер навчального закладу</td>
  </tr>
  <tr>
    <td>Area_id_old</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для старих даних (2014 рік)</td>
  </tr>
  <tr>
    <td>Area_id_new</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для нових даних (2017 рік і пізніше)</td>
  </tr>
  <tr>
    <td>Course_id</td>
    <td>int</td>
    <td>Унікальний номер спеціальності</td>
  </tr>
  <tr>
    <td>Total_score</td>
    <td>float</td>
    <td>Загальний бал заявки</td>
  </tr>
  <tr>
    <td>School_score</td>
    <td>float</td>
    <td>Бал атестата, вказаний в заявці</td>
  </tr>
  <tr>
    <td>Gov_exams</td>
    <td>dict (object in js)</td>
    <td>Результати ЗНО, у вигляді словника: назва предмету - бал, наприклад, {"Математика": 197.0, “Українська мова”: 188.5}</td>
  </tr>
  <tr>
    <td>Univ_exams</td>
    <td>dict (object in js)</td>
    <td>Результати фахових випробувань (аналогічно результатам ЗНО)</td>
  </tr>
  <tr>
    <td>Extra_points</td>
    <td>dict (object in js)</td>
    <td>Додаткові бали за олімпіади, МАН, підготовчі курси, наприклад, {“olymp”: 10.0, “prep”: 15.7, “man”: 10.0}</td>
  </tr>
  <tr>
    <td>Is_out_of_competition</td>
    <td>bool</td>
    <td>Чи є заява позаконкурсною</td>
  </tr>
  <tr>
    <td>Is_prioritized</td>
    <td>bool</td>
    <td>Чи є заява позачерговою</td>
  </tr>
  <tr>
    <td>Is_directed</td>
    <td>bool</td>
    <td>Чи є заява цільовим направленням</td>
  </tr>
  <tr>
    <td>Is_original</td>
    <td>bool</td>
    <td>Чи були подані оригінали документів</td>
  </tr>
  <tr>
    <td>Is_enrolled</td>
    <td>bool</td>
    <td>Чи було зараховано абітурієнта за цією заявою</td>
  </tr>
  <tr>
    <td>Num_applications</td>
    <td>int</td>
    <td>Кількість заяв абітурієнта (якщо вказано)</td>
  </tr>
  <tr>
    <td>Num_recommendations</td>
    <td>int</td>
    <td>Кількість рекомендацій за заявами абітурієнта (якщо вказано)</td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>int</td>
    <td>Пріоритет заяви абітурієнта (якщо вказано, для 2017 року і пізніше)</td>
  </tr>
  <tr>
    <td>Region_coef</td>
    <td>float</td>
    <td>Регіональний коефіцієнт (РК) (якщо вказано, для 2017 року і пізніше)</td>
  </tr>
  <tr>
    <td>Village_coef</td>
    <td>float</td>
    <td>Сільський коефіцєнт (СК) (якщо вказано, для 2017 року і пізніше)</td>
  </tr>
<tr>
    <td>Area_coef</td>
    <td>float</td>
    <td>Галузевий коефіцієнт (якщо вказано, для 2017 року і пізніше)</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>str</td>
    <td>Тимчасове поле, статус заяви для 2015 року і пізніше</td>
  </tr>
</table>


# Areas - таблиця галузей

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Area_id_old</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для старих даних (2014 рік)</td>
  </tr>
  <tr>
    <td>Area_id_new</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для нових даних (2017 і пізніше)</td>
  </tr>
  <tr>
    <td>Area_title</td>
    <td>str</td>
    <td>Назва галузі/сфери діяльності</td>
  </tr>
</table>


# Courses - таблиця спеціальностей

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Area_id_old</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для старих даних (2014 рік)</td>
  </tr>
  <tr>
    <td>Area_id_new</td>
    <td>int</td>
    <td>Унікальний номер галузі/сфери діяльності, для нових даних (2017 і пізніше)</td>
  </tr>
  <tr>
    <td>Area_title</td>
    <td>str</td>
    <td>Назва галузі/сфери діяльності</td>
  </tr>
  <tr>
    <td>Course_id</td>
    <td>int</td>
    <td>Унікальний номер спеціальності</td>
  </tr>
  <tr>
    <td>Course_title</td>
    <td>str</td>
    <td>Назва спеціальності</td>
  </tr>
</table>


# Universities - таблиця навчальних закладів

<table>
  <tr>
    <td>Name</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Univ_id</td>
    <td>int</td>
    <td>Унікальний номер навчального закладу</td>
  </tr>
  <tr>
    <td>Univ_type</td>
    <td>str</td>
    <td>Тип навчального закладу</td>
  </tr>
  <tr>
    <td>Univ_address</td>
    <td>str</td>
    <td>Адреса навчального закладу</td>
  </tr>
  <tr>
    <td>Is_state_owned</td>
    <td>bool</td>
    <td>Чи є навчальний заклад державним</td>
  </tr>
  <tr>
    <td>Univ_location</td>
    <td>str</td>
    <td>Назва населеного пункту, де знаходиться навчальний заклад (необов’язково), 
google maps api</td>
  </tr>
</table>

