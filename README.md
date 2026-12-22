<img src="./android-portfolio.svg" alt="Javier Uñate — Senior Android Engineer and founder of Gym Fitness Technology" width="100%">

<p align="center">
  <b>Javier Leonardo Uñate Romero</b> · Bogotá, Colombia<br>
  <a href="https://play.google.com/store/apps/dev?id=8259563491158815907">Google Play · Javier Uñate</a> &nbsp; · &nbsp; <a href="https://play.google.com/store/apps/dev?id=6714107968326890021">World Gym Fitness JS</a> &nbsp; · &nbsp; <a href="https://www.gymfitness.app/">Website</a> &nbsp; · &nbsp; <a href="#selected-products">Selected products</a>
</p>

<table align="center">
<tr>
<td align="center" valign="top" width="225"><h2>Since 2016</h2>Java for Android</td>
<td align="center" valign="top" width="225"><h2>5+ years</h2>Kotlin for Android</td>
<td align="center" valign="top" width="225"><h2>300+</h2>Apps shipped</td>
<td align="center" valign="top" width="225"><h2>≈ 8M</h2>Total downloads</td>
</tr>
</table>

I’ve been building native Android apps in **Java since 2016** and **Kotlin for over five years**. My work spans fitness, nutrition and personal finance. As an independent developer, I design the user experience, choose the architecture, write and test the code, and maintain each release. The figures above cover my work since 2016, including apps that have since been retired.

## Selected products

Six Android products across two Google Play accounts. Select a title to open its store listing or expand an engineering case for the reasoning behind a feature.

<table>
<tr>
<td valign="top" width="50%">
<sub><b>AI WORKOUT PLANNING</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=com.jleoapps.gymtotal&hl=en">Gym Fitness Workout</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.jleoapps.gymtotal&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/WvG6JqYTqcjm_zNeDvG51B9fov-46POqQBxcITpe_W4Mrqy6rzkBEoeEyNnqbQC4knVBGtphpBuVhLBuTKJMLh0=w2560-h1440-rw" alt="Gym Fitness Workout · Seven-day training plan"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=com.jleoapps.gymtotal&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/2WvgBichwYKBRJuHmdEPfhUoxecn87kMrJXHuJFKHxocDLBTnXHhrFuRqL9KBJDMT-dk_no7MvDRLgZJpVFeTA=w2560-h1440-rw" alt="Gym Fitness Workout · Set, repetition and weight tracking"></a></p>
<p>Generate a workout for today or a seven-day plan based on goals, equipment and availability. Track each set, rep and weight along the way.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>How do two planning paths share a training log?</b></p>
<p>A lifter who writes their own routine and someone following an AI plan both need to record the same things. I kept routine creation separate from the session log so either path leads to sets, reps and weights. The app has reached approximately four million downloads.</p>
</details>
</td>
<td valign="top" width="50%">
<sub><b>PERSONAL FINANCE</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=com.monance.finance&hl=en">Monance</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.monance.finance&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/pcsb/AEecphYA_DoPLW4GPdc69OkjhAxkJXUREAxGiDrCfHrPF0OVTK3DMSZsvBCIX1VvmhDw4aWjXDbgBvCkjL7sRqC6onMzz60Xgg=w2560-h1440-rw" alt="Monance · Monthly category budget"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=com.monance.finance&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/pcsb/AEecphatRJo15T0pRSJGRGr74FqctfeCQ3bRUTXMMMdH4Kqo_Xv99ptlj0BCPdqYIEWv54ncy9atV79XCxxvuHjRM2HrpyeWy_Q=w2560-h1440-rw" alt="Monance · Spending by category"></a></p>
<p>Monthly budgets show what is left to spend by category. Savings goals and spending reports help users decide how to allocate the next paycheck.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>What happens when an expense is retried?</b></p>
<p>I store the movement and its operation ID in one Room transaction. A matching retry succeeds without a second entry. Reusing the ID with different data triggers a conflict. I use integer minor units for money and validate currency compatibility before arithmetic.</p>
</details>
</td>
</tr>
<tr>
<td valign="top" width="50%">
<sub><b>FOOD RECOGNITION</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=com.worldfitnessjs.satisfy&hl=en">Satisfy</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.worldfitnessjs.satisfy&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/qH1rwjOt4HnzS_KZWSPe-FQFsToatycsHHS9HuqbzneH0vKEBz0j-VMJ2fxvBI_Uq9zmqeN59RHLHk-Gy4OIXQ=w2560-h1440-rw" alt="Satisfy · Capturing a meal photo"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=com.worldfitnessjs.satisfy&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/dBp1UwBkn5CpQ9Z3GsAGF_n1dzJJK4RTtAytTzZbcfEb2CFJXkAsG9LLblDzCCRLcos7SuzGt7o0zEPFGufe=w2560-h1440-rw" alt="Satisfy · Daily meal history"></a></p>
<p>A meal photo becomes a food analysis. Users can save the result and get suggestions informed by meals they have already logged that day.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>How does one scan inform the next meal?</b></p>
<p>I connected photo capture and gallery import to the same analysis flow. Saving a result adds it to the daily history. Recent meals and preferences give the next recommendation context, so a single photo is only the starting point.</p>
</details>
</td>
<td valign="top" width="50%">
<sub><b>ANDROID SENSORS</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=com.gymfitnesstech.stepcounter.tracker&hl=en">Step Counter</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.gymfitnesstech.stepcounter.tracker&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/y-0h2qORI2W6YCPpAmaJS0hkWOgH8vUAK8lDy1g4k30C582N2rOz6YIqaMLLS7dSHA-DmY_3D_sq5vhsCaNBmw=w2560-h1440-rw" alt="Step Counter · Daily steps and activity"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=com.gymfitnesstech.stepcounter.tracker&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/NnbnMIP9OiPFGjiVzgcJWx3nlALiOw-c_hfVzXgYyn5qWqIMxs9sDadszr1veuxVtrU1mqOdlPtGybOkPH3S2Q=w2560-h1440-rw" alt="Step Counter · Monthly activity calendar"></a></p>
<p>The app tracks walking in the background using phone sensors, without GPS. It turns daily counts into weekly trends and a monthly activity calendar.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>Why use sensors instead of location?</b></p>
<p>Users can track their activity without sharing a route. I used the phone’s motion sensors for counting and separated measured steps from estimates such as calories burned.</p>
</details>
</td>
</tr>
<tr>
<td valign="top" width="50%">
<sub><b>PERFORMANCE TRACKING</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=pullupsworkout.dominadas.pullupschallenge&hl=en">UMBRAL</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=pullupsworkout.dominadas.pullupschallenge&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/c-Qd6GqNHVEy0WCpGulKdQNrEb7OkHO2vha8ztC7S4d9yYaqSPUtN5N_Ubl1uJVaI-ji_B7vo4c13HJ35DSTUoY=w2560-h1440-rw" alt="UMBRAL · Personal pull-up plan"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=pullupsworkout.dominadas.pullupschallenge&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/6r8PFBwE09Fk-TEa6e3QrRj90bNgkTGTBSUoisUeIF9McpEOybeMebGTgxq9CC1gv2gBx8ziggKRsYyVMAw-L10=w2560-h1440-rw" alt="UMBRAL · Guided training session"></a></p>
<p>A short assessment builds a pull-up program, including a starting path for someone who cannot yet complete a strict repetition.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>How do you measure a first pull-up fairly?</b></p>
<p>I track strict reps, assisted reps and timed holds separately. A longer hold can show progress without inflating the strict-rep record. The coach uses completed sets to adjust future targets and suggest recovery time.</p>
</details>
</td>
<td valign="top" width="50%">
<sub><b>ADAPTIVE TRAINING</b></sub>
<h3><a href="https://play.google.com/store/apps/details?id=com.adaptacy.app&hl=en">Adaptacy</a></h3>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.adaptacy.app&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/pcsb/AEecphZESilcLtou2ZWlMMCNRPclSxj1OlFtXSEJlv-f7ArMIMRhfKxU7vY84rj1omMaWRRR0hQxcNZKcMvIfHX8fC2cqhYj9IhI=w2560-h1440-rw" alt="Adaptacy · Selecting available time"></a> &nbsp; <a href="https://play.google.com/store/apps/details?id=com.adaptacy.app&hl=en"><img width="46%" src="https://play-lh.googleusercontent.com/pcsb/AEecphbVUWBwm-_NWKRzgIIFtfBmnAarInzFRIrmatzMZf2e-1LdvQaZig-6SOEeCRyfmCw_yog1sXNVZrBZ5xOj8hyvv4nTBr9K=w2560-h1440-rw" alt="Adaptacy · Explanation of workout changes"></a></p>
<p>A weekly plan can change when a user has less time or different equipment. The app explains what changed before the workout starts.</p>
<details><summary><b>Engineering case</b></summary>
<p><b>How do you make an adapted session understandable?</b></p>
<p>I made time and equipment explicit inputs to the adjustment flow. The user can review why the session changed and see where it fits in the week. In Adaptacy’s Java code, I used repositories to separate data access from the UI and WorkManager to schedule recurring notifications.</p>
</details>
</td>
</tr>
</table>

## More engineering work

**Camera integration** · [Muscle Mass Calorie Tracker](https://play.google.com/store/apps/details?id=gymfitness.macrocalculator.caloriecounter&hl=en) uses CameraX and Gemini through Firebase AI to help identify food from photos.

**Purchase verification** · In RepForge and Adaptacy, I integrated Google Play Billing. RepForge tests cover altered purchase data, malformed signatures and unexpected signing keys.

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

I keep my commercial source code in private repositories. Screenshots come from my public Google Play listings.
