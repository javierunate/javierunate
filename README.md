<img src="./android-portfolio.svg" alt="Javier Uñate — Senior Android Engineer and founder of Gym Fitness Technology" width="100%">

<p align="center">
  <b>Javier Leonardo Uñate Romero</b> · Bogotá, Colombia<br>
  <a href="https://play.google.com/store/apps/dev?id=8259563491158815907">Google Play portfolio</a> &nbsp; · &nbsp; <a href="https://www.gymfitness.app/">Website</a> &nbsp; · &nbsp; <a href="#engineering-notes">Engineering notes</a>
</p>

<table align="center">
<tr>
<td align="center" valign="top" width="225"><h2>2016</h2>First Android app</td>
<td align="center" valign="top" width="225"><h2>300+</h2>Apps shipped</td>
<td align="center" valign="top" width="225"><h2>≈ 8M</h2>Total downloads</td>
<td align="center" valign="top" width="225"><h2>5+ years</h2>Kotlin experience</td>
</tr>
</table>

I build Android products for fitness, nutrition and personal finance. As an independent developer, I design the user experience, choose the architecture, write and test the code, and maintain each release. The figures above cover my work since 2016, including apps that have since been retired.

## Selected apps

<table>
<tr>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=com.jleoapps.gymtotal"><img src="https://play-lh.googleusercontent.com/SOnaq-EqlGtz17fS9xB_TnjwOOHG3Kn-AQiizoTGHhGrbL92_uelDBiPc_ha-fAJd1CjcmlqMQYKWZnRxNRTvw=s64-rw" alt="Gym Fitness Workout icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=com.jleoapps.gymtotal">Gym Fitness Workout</a></h3>
<p>AI workouts for today or a full week, tailored to goals, equipment and availability.</p>
<sub><b>~4M downloads</b></sub>
</td>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=com.monance.finance"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphbBwMl0MyHHynmbH-nAtJDl_B3EaecdUPAY8YKZT2vn0UAHA6ydc7w22aMf32VA0mg-xUEsC9hz0uPjnEoh-wgHOMo6Zy8=s256-rw" alt="Monance icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=com.monance.finance">Monance</a></h3>
<p>Monthly budgets, savings goals and spending trends with biometric access and encrypted backups.</p>
<sub><b>Personal finance</b></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=com.adaptacy.app"><img src="https://play-lh.googleusercontent.com/GiiwMohKGm9At6Sxms7gsNyHxyChvbJZ04YBXLswKiX6W1AkksQsoINPS-348bn-UpH74F0qZiZLS1xFScnGBA=s256-rw" alt="Adaptacy icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=com.adaptacy.app">Adaptacy</a></h3>
<p>Personalized training plans, guided sessions and progress reviews as routines evolve.</p>
<sub><b>Adaptive training</b></sub>
</td>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=gymfitness.macrocalculator.caloriecounter"><img src="https://play-lh.googleusercontent.com/eVVO-7WmP2SUcME4Rq9BxB7dDNsYmO18YwG_p6__LFT3vnWiuK52oj-nuGwAr2PlQjd0GLTp2Zo79Zj0GrEd=s256-rw" alt="Muscle Mass Calorie Tracker icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=gymfitness.macrocalculator.caloriecounter">Muscle Mass Calorie Tracker</a></h3>
<p>Nutrition planning and macro targets, with CameraX and Gemini for photo-based food recognition.</p>
<sub><b>Computer vision</b></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=intervaltimer.workouttimer.tabatatimer"><img src="https://play-lh.googleusercontent.com/yEsUELxh_IzaH00I7Z-AyUxUTnOQrWXkMwNSUlhSL5ekam-JMfl52RnwD-jpvyCcOGqhK0_NWVW98zKfN-o=s256-rw" alt="IntervalFit icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=intervaltimer.workouttimer.tabatatimer">IntervalFit</a></h3>
<p>Custom work and rest intervals for timed workouts, from short circuits to longer sessions.</p>
<sub><b>Interval training</b></sub>
</td>
<td width="50%" valign="top">
<a href="https://play.google.com/store/apps/details?id=legworkouts.legsworkoutapp.legexerciseappformen"><img src="https://play-lh.googleusercontent.com/4MTd3ikAnDJb4zO-MJRjDLaImX9_QxCiXxhKXMqtRsj7jxV4aqSt03K-MJlzls8zn4tfg3ENcr6R1YNz24Y2Vg=s256-rw" alt="Leg Workouts for Men icon" width="54" height="54"></a>
<h3><a href="https://play.google.com/store/apps/details?id=legworkouts.legsworkoutapp.legexerciseappformen">Leg Workouts for Men</a></h3>
<p>A focused library of lower-body routines for strength, muscle growth and endurance.</p>
<sub><b>Strength training</b></sub>
</td>
</tr>
</table>

## Engineering notes

**How do you keep a retry from recording the same expense twice?**  
In Monance, I store the operation ID and the financial entry in a single Room transaction. A matching retry returns the previous outcome. A conflicting request with the same ID is rejected.

**How do you make a workout planner useful to beginners and experienced lifters?**  
In Gym Fitness Workout, I built two paths into the same training log. Users can design a routine themselves or generate one with AI. Both paths let them track sets, reps and weights during the session.

**How do you test subscription access?**  
I integrated Google Play Billing in RepForge and Adaptacy. In RepForge, I added tests for altered purchase data, malformed signatures and signatures from the wrong key.

<details>
<summary><b>Android stack and release workflow</b></summary>

| Area | Tools and practices |
| --- | --- |
| Android UI | Kotlin, Java, Jetpack Compose, Material 3 |
| Architecture | Kotlin Multiplatform, MVVM, repositories, Coroutines, StateFlow |
| Data | Room, SQLite, DataStore, Firestore |
| Security | Android Keystore, BiometricPrompt, AES-GCM, Firebase App Check |
| Quality | Manual UX testing, JUnit, Espresso, Crashlytics |
| Delivery | Git, Gradle, Google Play Console, Google Play Billing |

</details>

---

My commercial source code stays in private repositories. You can explore the [published apps on Google Play](https://play.google.com/store/apps/dev?id=8259563491158815907) and see the design and engineering decisions behind them here.
