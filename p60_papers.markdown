---
layout: page
title: Papers
permalink: /papers/
---

## Research Papers by CAHC

The Center for Ancient History and Culture (CAHC) is built on a rich legacy of interdisciplinary research. This page hosts the collected works of our distinguished mentor and key researcher, **Prof. R.N. Iyengar** ([**Google Scholar Profile**](https://scholar.google.co.in/citations?user=KISAL2oAAAAJ&hl=en)), whose pioneering scholarship in ancient Indian astronomy, mathematics, and earth sciences spans over 40 years. While many of these seminal papers predate the Center, they established the rigorous methodology that continues to drive our mission. This collection serves as a living archive, expanding to include contributions from the Center's current research team.

### Browse Papers

<!--
OPTIONAL: Patra Darpan Iframe Integration
Available in darpan_p60.html if persistent embedding is required in the future.
<div style="margin-bottom: 2rem;">
{% include darpan_p60.html %}
</div>
-->

<div style="margin: 20px 0 30px 0;">
  <a href="https://patra-darpan.netlify.app/?search=Juni&theme=light" target="_blank" class="explorer-button">📂 Explore Work of CAHC Researchers (Advanced Tools)</a>
</div>

Use the search box below to filter papers by title, author, category, or year.

<style>
.explorer-button {
    display: inline-block;
    padding: 14px 28px;
    background-color: #26d1a1;
    color: white !important;
    text-decoration: none;
    border-radius: 6px;
    font-size: 18px;
    font-weight: 500;
    border: none;
    cursor: pointer;
    transition: background-color 0.3s ease, transform 0.2s ease;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.explorer-button:hover {
    background-color: #1fb892;
    transform: translateY(-2px);
    text-decoration: none;
    box-shadow: 0 4px 8px rgba(0,0,0,0.15);
}

#paperSearchInput {
  background-position: 10px 12px;
  background-repeat: no-repeat;
  width: 100%;
  font-size: 16px;
  padding: 12px 20px 12px 40px;
  border: 1px solid #ddd;
  margin-bottom: 12px;
}

#filterContainer {
  margin-bottom: 20px;
  font-size: 16px;
  color: #444;
  display: flex;
  align-items: center;
  gap: 20px;
  background: #f9f9f9;
  padding: 12px 15px;
  border-radius: 6px;
  border: 1px solid #eee;
}

.filter-label {
  font-weight: 600;
  margin-right: 5px;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 15px;
}

.checkbox-group label {
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 4px 8px;
  border-radius: 4px;
  transition: background 0.2s;
}

.checkbox-group label:hover {
  background: #eee;
}

.checkbox-group input {
  cursor: pointer;
  width: 18px;
  height: 18px;
}
</style>

<input type="text" id="paperSearchInput" onkeyup="applyFilters()" placeholder="Search for papers, years, sources...">

<div id="filterContainer" style="display: none;">
  <span class="filter-label">Show:</span>
  <div class="checkbox-group">
    <label title="Show scholarly research papers"><input type="checkbox" id="filterPaper" onchange="applyFilters()"> 📄 Papers</label>
    <label title="Show popular articles and essays"><input type="checkbox" id="filterArticle" onchange="applyFilters()"> ✍️ Articles</label>
  </div>
</div>

<script>
function applyFilters() {
  var input = document.getElementById("paperSearchInput");
  var filter = input.value.toUpperCase();
  var table = document.querySelector("table");
  if (!table) return;
  var tr = table.getElementsByTagName("tr");
  
  var paperChecked = document.getElementById("filterPaper").checked;
  var articleChecked = document.getElementById("filterArticle").checked;
  var anyChecked = paperChecked || articleChecked;
  
  var visibleCount = 0;

  for (var i = 0; i < tr.length; i++) {
    var tds = tr[i].getElementsByTagName("td");
    if (tds.length > 0) {
      var kind = tr[i].getAttribute("data-kind") || "paper"; 
      
      var kindMatch = !anyChecked || 
                     (kind === "paper" && paperChecked) || 
                     (kind === "article" && articleChecked);
      
      var textMatch = false;
      for (var j = 0; j < tds.length; j++) {
        if (tds[j].textContent.toUpperCase().indexOf(filter) > -1) {
          textMatch = true;
          break;
        }
      }
      
      if (kindMatch && textMatch) {
        tr[i].style.display = "";
        visibleCount++;
        tds[0].textContent = visibleCount;
      } else {
        tr[i].style.display = "none";
      }
    }
  }
}

// Fallback for static rows (no data-kind available)
function filterPapers() { applyFilters(); }
</script>

| #   | Year | Category      | Paper Title                                                                                                                                                                                                                    | Author                                           | Source                                              |
| --- | ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ | --------------------------------------------------- |
| 1   | 2026 | Literature    | [**Be Everyone’s Pupil: An Eleventh-Century Kashmir Poet On What Makes A Student**](https://swarajyamag.com/ideas/be-everyones-pupil-an-eleventh-century-kashmir-poet-on-what-makes-a-student)                                | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 2   | 2026 | Literature    | [**The princess who beat the deepfake: Knowledge first, the blink later**](https://www.theweek.in/news/sci-tech/2026/12/03/mythology-of-deepfakes-nala-damayanti.html)                                                         | R. S. Hariharan                                  | The Week                                            |
| 3   | 2026 | Literature    | [**The swindlers who never lied**](https://www.theweek.in/news/biz-tech/2026/11/25/sebi-whatsapp-investment-fraud-warning.html)                                                                                                | R. S. Hariharan                                  | The Week                                            |
| 4   | 2026 | Literature    | [**India Spoke Of ‘Deshabhasha’ Long Before ‘Mother Tongue’ Came Along**](https://swarajyamag.com/ideas/india-spoke-of-deabh-long-before-mother-tongue-came-along)                                                             | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 5   | 2026 | Mathematics   | [**The Proofs Historians Said Indian Mathematics Lacked**](https://swarajyamag.com/ideas/the-proofs-historians-said-indian-mathematics-lacked)                                                                                 | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 6   | 2026 | Literature    | [**Why Retell a Story Everyone Knows?**](https://zenodo.org/records/21870633/files/Why_Retell_a_Story_Everyone_Knows.pdf?download=1)                                                                                           | R. S. Hariharan                                  | The Atharva Forum                                   |
| 7   | 2026 | Literature    | [**The Queen Who Wrote The War: Gangādevī And Her Madhurāvijayam**](https://swarajyamag.com/culture/the-queen-who-wrote-the-war-gangdev-and-her-madhurvijayam)                                                                 | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 8   | 2026 | Literature    | [**Can You Mock God? This Sanskrit Poet Did — And That's Worship**](https://swarajyamag.com/ideas/can-you-mock-god-this-sanskrit-poet-did-and-thats-worship)                                                                   | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 9   | 2026 | Jyotisha      | [**When Time Was Measured In Sound**](https://swarajyamag.com/ideas/when-time-was-measured-in-sound)                                                                                                                           | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 10  | 2026 | Culture       | [**Vivaan, Aarav, Kalu, Chhotu... India's Naming Crisis That Rajasthan Is Trying To Fix**](https://swarajyamag.com/ideas/indias-naming-crisis-rajasthan-is-trying-to-fix-it-urban-india-doesnt-even-know-it-has-the-problem)   | Nishtha Anushree, R. S. Hariharan                | Swarajya Magazine                                   |
| 11  | 2026 | Literature    | [**Krishna Is Shiva: A Philosophical Secret Hidden in a Sanskrit Poem**](https://swarajyamag.com/ideas/krishna-is-shiva-a-philosophical-secret-hidden-in-a-sanskrit-poem)                                                      | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 12  | 2026 | Rainfall      | [**How Ancient India Predicted Rains Before The Arrival Of Modern Science**](https://swarajyamag.com/ideas/how-ancient-india-predicted-rains-before-the-arrogance-of-modern-science)                                           | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 13  | 2026 | Jyotisha      | [**Did India Lack Historical Consciousness? Or Did India Understand Time Differently?**](https://swarajyamag.com/ideas/did-india-lack-historical-consciousness-or-is-it-just-that-india-understood-time-differently)           | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 14  | 2026 | Literature    | [**A Forgotten Indian Theory Of How Power Turns Comic Before It Turns Cruel**](https://swarajyamag.com/culture/a-forgotten-indian-theory-of-how-power-turns-comic-before-it-turns-cruel)                                       | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 15  | 2026 | Jyotisha      | [**ಧ್ರುವ ನಕ್ಷತ್ರ: ಕೇವಲ ಭಕ್ತಿಯ ಕಥೆಯೋ ಅಥವಾ 5000 ವರ್ಷಗಳ ಹಿಂದಿನ ಖಗೋಳ ವಿಸ್ಮಯವೋ?**](https://www.techvaidyaglobal.com/news/dhruva-nakshatra-ancient-indian-astronomy-thuban-star-science)                                           | R. S. Hariharan                                  | TechVaidya Global                                   |
| 16  | 2025 | Literature    | [**The Scope of Aṣṭādaśavarṇana in the Mahākāvya Mathurābhyudaya**](../assets/cached_papers/rni/The_Scope_of_Ashtadashavarnana.pdf)                                                                                            | Shankar Rajaraman, R. S. Hariharan               | Karnataka Sanskrit 8.1                              |
| 17  | 2025 | Jyotisha      | [**Purāṇic Dhruva Was Not A Myth: How Ancient India Remembered A Real Pole Star**](https://swarajyamag.com/ideas/puric-dhruva-was-not-a-myth-how-ancient-india-remembered-a-real-pole-star)                                    | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 18  | 2025 | Literature    | [**How A Sanskrit Play Brings Ancient Theatre Into Today's Bengaluru**](https://swarajyamag.com/books/how-a-sanskrit-play-brings-ancient-theatre-into-todays-bengaluru)                                                        | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 19  | 2025 | Literature    | [**Rāmānuyātram: The Modern Ratha Yatra In Classical Sanskrit**](https://swarajyamag.com/books/rmnuytram-the-modern-ratha-yatra-in-classical-sanskrit)                                                                         | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 20  | 2025 | Jyotisha      | [**Before Space Science, There Was Mahāsalilam: Rediscovery Of India's Oldest Astronomical Text**](https://swarajyamag.com/ideas/before-space-science-there-was-mahsalilam-rediscovery-of-indias-oldest-astronomical-text)     | R. S. Hariharan                                  | Swarajya Magazine                                   |
| 21  | 2025 | Literature    | [**A Comparative Study of the Kaṁsavadha Episode in Select Nāṭakas, Campū-kāvyas, Gadya-kāvyas, and Khaṇḍa-kāvyas**](../assets/cached_papers/rni/QJMS_116_2_Kamasvada_compare.pdf)                                             | R. S. Hariharan, Shankar Rajaraman               | QJMS 116.2                                          |
| 22  | 2025 | Jyotisha      | [**Characterisation of Elapsed Time as Historical Past in Hinduism**](../assets/cached_papers/rni/QJMS_116_2_Hindu_Time.pdf)                                                                                                   | R.N. Iyengar                                     | QJMS 116.2                                          |
| 23  | 2025 | Literature    | [**Stupidity is not a laughing matter**](../assets/cached_papers/rni/ajpem_2025_no_laugh.pdf)                                                                                                                                  | Warija Adiga                                     | AJPEM                                               |
| 24  | 2025 | Literature    | [**Śukanāsopadeśa for Project Managers**](../assets/cached_papers/rni/ajpem_2025_sukanasopdesa.pdf)                                                                                                                            | Warija Adiga                                     | AJPEM                                               |
| 25  | 2025 | Literature    | [**Visibility, a Tool to Ethical Project Management**](../assets/cached_papers/rni/ajpem_2025_ethical_project.pdf)                                                                                                             | Warija Adiga                                     | AJPEM                                               |
| 26  | 2025 | Literature    | [**सुजयभारतमनः (Sujayabhāratamanaḥ: Binary System in Piṅgala's Chandaḥśāstra)**](../assets/cached_papers/rni/bhavitavyam_2025_sujayabharatamanah.pdf)                                                                           | Warija Adiga                                     | Saṃskṛta-Bhavitavyam 70.8                           |
| 27  | 2024 | Literature    | [**A Comparative Analysis of the Kaṁsavadha Episode Across Various Purāṇic Texts**](../assets/cached_papers/rni/A_Comparitive_analysis_of_Kamsavadha_episode_in_Puranic_Texts.pdf)                                             | R. S. Hariharan, Shankar Rajaraman               | Shodhsamhita XI.2                                   |
| 28  | 2024 | Literature    | [**A Comparative Analysis of the Kaṁsavadha Episode in Select Sanskrit Mahākāvyas**](../assets/cached_papers/rni/mahisvini_2024_kamsavadha.pdf)                                                                                | R. S. Hariharan, Shankar Rajaraman               | Mahasvini Vol. 2                                    |
| 29  | 2023 | Jyotisha      | [**Equinoctial full moon of the Brahmāṇḍa Purāṇa and the nakṣatra solar zodiac starting from summer...**](../assets/cached_papers/rni/01_58_4.pdf)                                                                             | R.N. Iyengar, Sunder Chakravarty                 | IJHS 58.4                                           |
| 30  | 2022 | Literature    | [**The Sound of Silence**](../assets/cached_papers/rni/ajpem_2022_silence.pdf)                                                                                                                                                 | Warija Adiga                                     | AJPEM                                               |
| 31  | 2021 | Education     | [**Indian Heritage of Gurukula System Ethics, Student-Teacher Relationship**](../assets/cached_papers/rni/Indian_Heritage_of_Gurukula_System_Ethic.pdf)                                                                        | R.N. Iyengar                                     | Asian Journal of Professional Ethics and Management |
| 32  | 2021 | Jyotisha      | [**Transit of sun through the seasonal naksatra cycle in the Vrddha-Gārgīya Jyotisa**](../assets/cached_papers/rni/1.pdf)                                                                                                      | R.N. Iyengar, Sunder Chakravarty                 | IJHS 56.3&4                                         |
| 33  | 2020 | Jyotisha      | [**Akṣara the Basic Unit of Time Measure in Ancient India**](../assets/cached_papers/rni/Vol55_3_2020__Art01.pdf)                                                                                                              | R.N. Iyengar, H. S. Sudarshan, Anand Viswanathan | IJHS 55.3                                           |
| 34  | 2019 | Jyotisha      | [**Vṛddhagārgīya Jyotiṣa (Part 1): Introduction**](../assets/cached_papers/rni/$T_A_T_T_V_A_D_E_P_A_H_Journal_of_Academy.pdf)                                                                                                  | R.N. Iyengar, H.S. Sudarshan, Anand Viswanathan  | Tattvadipa 25 (1)                                   |
| 35  | 2019 | Jyotisha      | [**Vṛddhagārgīya Jyotiṣa (Part 2): Nakṣatra-karma-guṇa**](../assets/cached_papers/rni/$Vddhagargiya_Jyotisa_2_Continued_from_p.pdf)                                                                                            | R.N. Iyengar, H.S. Sudarshan, Anand Viswanathan  | Tattvadipa 25 (2)                                   |
| 36  | 2019 | Jyotisha      | [**Vṛddhagārgīya Jyotiṣa (Part 3): Tithi-karma-guṇa**](../assets/cached_papers/rni/vddhagargiya_jyotisa_3.pdf)                                                                                                                 | R.N. Iyengar, H.S. Sudarshan, Anand Viswanathan  | Tattvadipa 25 (3-4)                                 |
| 37  | 2018 | Jyotisha      | [**Archaeo astronomy and Ancient Indian Chronology**](../assets/cached_papers/rni/rni-ichr-archaeo-astronomy-2018.pdf)                                                                                                         | R.N. Iyengar                                     | ICHR National Conference                            |
| 38  | 2018 | Jyotisha      | [**Concept of Sruti, Svara and Raga of Classical Music in Sanskrit Texts**](../assets/cached_papers/rni/Vol53_2_2018__Art01.pdf)                                                                                               | R.N. Iyengar                                     | IJHS 53.2                                           |
| 39  | 2018 | Literature    | [**Well-being and Self-transformation in Indian Psychology**](../assets/cached_papers/rni/ijts_2018_well_being.pdf)                                                                                                            | Sangeetha Menon, Shankar Rajaraman               | IJTS 37.1                                           |
| 40  | 2018 | Jyotisha      | [**Narada Silpasastra Sanskrit Text on Architectural Civil Engineering - Preface and TOC**](../assets/cached_papers/rni/Narada_Silpasastra_Sanskrit_Text_on_Arch.pdf)                                                          | R.N. Iyengar, K.S. Kannan, S.Y. Wakankar         | Jain University Press                               |
| 41  | 2017 | Jyotisha      | [**Concept of Probability in Sanskrit Texts**](../assets/cached_papers/rni/Concept_of_Probability_in_Sanskrit_Texts.pdf)                                                                                                       | R.N. Iyengar                                     | ICPR Seminar                                        |
| 42  | 2016 | Jyotisha      | [**Ancient Indian Astronomy in Vedic Texts**](../assets/cached_papers/rni/$Ancient_Indian_Astronomy_in_Vedic_Texts.pdf)                                                                                                        | R.N. Iyengar                                     | International Conference on Oriental Astronomy      |
| 43  | 2016 | Jyotisha      | [**Comets and meteorites in the Ṛgveda**](../assets/cached_papers/rni/rni-extract-comets-meteors-vedas-2016.pdf)                                                                                                               | R.N. Iyengar                                     | International Conference on Oriental Astronomy      |
| 44  | 2015 | Earth Science | [**Comparison of Seismic Qualification Challenges**](../assets/cached_papers/rni/Comparison_of_Seismic_Qualification_Chal.pdf)                                                                                                 | R.N. Iyengar                                     | SMiRT Conference                                    |
| 45  | 2015 | Jyotisha      | [**Location of the Vedic Iria and its Archaeo-geography**](../assets/cached_papers/rni/Location_of_the_Vedic_Iria_and_its_Arch.pdf)                                                                                            | R.N. Iyengar                                     | National Vedic Conference                           |
| 46  | 2014 | Jyotisha      | [**Book Review: R.N. Iyengar - Parasaratantra: Ancient Sanskrit Text on Astronomy and Natural Sciences**](../assets/cached_papers/rni/Vol49_2_10_BookReview.pdf)                                                               | S. Jagannatha                                    | IJHS 49.2                                           |
| 47  | 2014 | Jyotisha      | [**Parasara Tantra an Ancient Text on Natural Sciences**](../assets/cached_papers/rni/$Parasara_Tantra_an_Ancient_Text_on_Natur.pdf)                                                                                           | R N. Iyengar                                     | SATAS Symposium                                     |
| 48  | 2014 | Jyotisha      | [**Parasara's Six Season Solar Zodiac and Heliacal Visibility of Star Agastya in 1350-1130 BC**](../assets/cached_papers/rni/Vol49_3_1_RN_Iyengar.pdf)                                                                         | R.N. Iyengar                                     | IJHS 49.3                                           |
| 49  | 2013 | Literature    | [**Sound Play and the Madhurā Vijaya of Gaṅgādevī**](../assets/cached_papers/rni/alt_2013_madhura_vijaya.pdf)                                                                                                                  | Shankar Rajaraman, Venetia Kotamraju             | ALT 1.4                                             |
| 50  | 2012 | Jyotisha      | [**Historical Notes: Archaeo-Astronomical Significance of the Vedic Darsapaurnamasa Altar**](../assets/cached_papers/rni/Vol47_3_6_RNIyengar.pdf)                                                                              | R.N. Iyengar and V.H. Satheeshkumar              | IJHS 47.3                                           |
| 51  | 2011 | Jyotisha      | [**Dhruva the Ancient Indian Pole Star: Fixity Rotation and Movement**](../assets/cached_papers/rni/Vol46_1_2_RNIyenger.pdf)                                                                                                   | R.N. Iyengar                                     | IJHS 46.1                                           |
| 52  | 2010 | Jyotisha      | [**Comets and Meteoritic Showers in the Rigveda and their significance**](../assets/cached_papers/rni/Vol45_1_1_RNIyengar.pdf)                                                                                                 | R.N. Iyengar                                     | IJHS 45.1                                           |
| 53  | 2009 | Jyotisha      | [**Connections Between The Vedanga Jyotisa And Other Vedic Literature**](../assets/cached_papers/rni/Vol44_3_1_RNIyengar.pdf)                                                                                                  | R.N. Iyengar                                     | IJHS 44.3                                           |
| 54  | 2009 | Rainfall      | [**Monsoon rainfall cycles as depicted in ancient Sanskrit texts**](../assets/cached_papers/rni/Rainfall_cycles_in_Ancient_Sanskrit_Text.pdf)                                                                                  | R.N. Iyengar                                     | Current Science 97.3                                |
| 55  | 2008 | Jyotisha      | [**Archaic Astronomy of Parāśara and Vṛddha Garga**](../assets/cached_papers/rni/Vol43_1_1_RNIyengar.pdf)                                                                                                                      | R.N. Iyengar                                     | IJHS 43.1                                           |
| 56  | 2007 | Jyotisha      | [**A Profile of Indian Astronomy before the Siddhāntic Period**](../assets/cached_papers/rni/profile_of_indian_astronomy_before_siddhantic_period.pdf)                                                                         | R.N. Iyengar                                     | ASERVE Conference Hyderabad                         |
| 57  | 2007 | Earth Science | [**Estimation of seismic spectral acceleration in Peninsular India**](../assets/cached_papers/rni/Estimation_of_seismic_spectral_accelerat.pdf)                                                                                | S.T.G. Raghu Kanth, R.N. Iyengar                 | J. Earth Syst. Sci. 116.3                           |
| 58  | 2007 | Earth Science | [**Geographical location of Vedic Iriṇa in Southern Rajasthan**](../assets/cached_papers/rni/geographical_location_of_vedic_irina_in_southern_rajasthan.pdf)                                                                   | R.N. Iyengar, B.P. Radhakrishna                  | J. Geol. Soc. India 70.5                            |
| 59  | 2006 | Rainfall      | [**Forecasting of seasonal monsoon rainfall at subdivisional level**](../assets/cached_papers/rni/Forecasting_of_seasonal_monsoon_rainfall.pdf)                                                                                | R.N. Iyengar, S.T.G. Raghu Kanth                 | Current Science 91.3                                |
| 60  | 2006 | Jyotisha      | [**Historical Notes: Eclipse Period 3339 in Rigveda in support of R.N. Iyengar’s Thesis**](../assets/cached_papers/rni/Vol41_3_5_RNIyengar.pdf)                                                                                | K D Abhyankar                                    | IJHS 41.3                                           |
| 61  | 2006 | Earth Science | [**On some comet observations in ancient India**](../assets/cached_papers/rni/on_some_comet_observations_in_ancient_india.pdf)                                                                                                 | R.N. Iyengar                                     | J. Geol. Soc. India 67.3                            |
| 62  | 2006 | Earth Science | [**Seismic hazard estimation for Mumbai city**](../assets/cached_papers/rni/Seismic_hazard_estimation_for_Mumbai_cit.pdf)                                                                                                      | S.T.G. Raghu Kanth, R.N. Iyengar                 | Current Science 91.11                               |
| 63  | 2006 | Jyotisha      | [**Some Celestial Observations associated with Krsna–lore**](../assets/cached_papers/rni/Vol41_1_1_RNIyengar.pdf)                                                                                                              | R.N. Iyengar                                     | IJHS 41.1                                           |
| 64  | 2006 | Earth Science | [**Strong Ground Motion Estimation During the Kutch,India Earthquake**](../assets/cached_papers/rni/Strong_Ground_Motion_Estimation_During_t.pdf)                                                                              | S.T.G. Raghu Kanth, R.N. Iyengar                 | Pure appl. geophys. 163                             |
| 65  | 2005 | Jyotisha      | [**Eclipse Period Number 3339 in the Ṛgveda**](../assets/cached_papers/rni/Vol2_2005_01.pdf)                                                                                                                                   | R.N. Iyengar                                     | IJHS 40.2                                           |
| 66  | 2005 | Earth Science | [**Evolution of the Western Coastline of India and the Probable Location of Dwaraka of Krishna**](../assets/cached_papers/rni/evolution_of_the_western_coastline_of_india_and_the_probable_location_of_dwaraka_of_krishna.pdf) | R.N. Iyengar, B.P. Radhakrishna                  | J. Geol. Soc. India 66.3                            |
| 67  | 2005 | Jyotisha      | [**Interview with Prof RN Iyengar**](../assets/cached_papers/rni/Interview_with_Prof_RN_Iyengar.pdf)                                                                                                                           | B.K. Raghu Prasad, C.S. Manohar, D.Roy           | Article                                             |
| 68  | 2005 | Rainfall      | [**Intrinsic mode functions and a strategy for forecasting Indian monsoon rainfall**](../assets/cached_papers/rni/Intrinsic_mode_functions_and_a_strategy.pdf)                                                                 | R.N. Iyengar, S.T.G. Raghu Kanth                 | Meteorol. Atmos. Phys. 90                           |
| 69  | 2005 | Jyotisha      | [**Vedic Irinna and the Rann of kutch**](../assets/cached_papers/rni/Vedic_Irinn_a_and_the_Rann_of_kutch.pdf)                                                                                                                  | R.N. Iyengar, B.P.Radhakrishna, S.S.Mishra       | Journal of the Geological Society of India 70       |
| 70  | 2004 | Rainfall      | [**Description of rainfall variability in Bṛhat Saṃhitā of Varāhamihira**](../assets/cached_papers/rni/Description_of_rainfall_variability_in_B.pdf)                                                                           | R.N. Iyengar                                     | Current Science 87.4                                |
| 71  | 2004 | Earth Science | [**Microzonation of earthquake hazard in Greater Delhi area**](../assets/cached_papers/rni/Microzonation_of_earthquake_hazard_in_Gr.pdf)                                                                                       | R.N. Iyengar, S. Ghosh                           | Current Science 87.9                                |
| 72  | 2004 | Jyotisha      | [**Profile of A Natural Disaster in Ancient Sanskrit Literature**](../assets/cached_papers/rni/Vol39_1_2_RNIyengar.pdf)                                                                                                        | R.N. Iyengar                                     | IJHS 39.1                                           |
| 73  | 2003 | Jyotisha      | [**Internal Consistency of Eclipses and Planetary Positions in Mahabharata**](../assets/cached_papers/rni/Vol38_2_1_RNIyengar.pdf)                                                                                             | R.N. Iyengar                                     | IJHS 38.2                                           |
| 74  | 2001 | Earth Science | [**Earthquake source model using strong motion displacement as response of finite elastic media**](../assets/cached_papers/rni/Earthquake_source_model_using_strong_mot.pdf)                                                   | R.N. Iyengar, Shailesh KR Agrawal                | Proc. Indian Acad. Sci (Earth Planet. Sci.) 110.1   |
| 75  | 2000 | Earth Science | [**Seismic status of Delhi megacity**](../assets/cached_papers/rni/Seismic_status_of_Delhi_megacity.pdf)                                                                                                                       | R.N. Iyengar                                     | Current Science 79.5                                |
| 76  | 1999 | Jyotisha      | [**Earthquake History of India in Medieval Times**](../assets/cached_papers/rni/Vol34_3_2_RNIyengar.pdf)                                                                                                                       | R.N. Iyengar, Devendra Sharma, J.M. Siddiqui     | IJHS 34.3                                           |
| 77  | 1999 | Earth Science | [**Earthquakes in ancient India**](../assets/cached_papers/rni/Earthquakes_in_ancient_India.pdf)                                                                                                                               | R.N. Iyengar                                     | Current Science 77.6                                |
| 78  | 1999 | Earth Science | **Some earthquakes of the Himalayan region from historical sources**                                                                                                                                                           | R.N. Iyengar, D. Sharma                          | Himalayan Geology 20.1                              |
| 79  | 1996 | Earth Science | [**Some earthquakes of Kashmir from historical sources**](../assets/cached_papers/rni/some_earthquakes_of_kashmir_from_historical_sources.pdf)                                                                                 | R.N. Iyengar, Devendra Sharma                    | Current Science 71.4                                |
| 80  | 1993 | Engineering   | [**Dynamic response of a beam on elastic foundation of finite depth under a moving force**](../assets/cached_papers/rni/Dynamic_response_of_a_beam_on_elastic_fo.pdf)                                                          | O.R. Jaiswal , R.N. Iyengar                      | Acta Mechanica 96                                   |
| 81  | 1991 | Rainfall      | [**Application of principal component analysis to understand variability of rainfall**](../assets/cached_papers/rni/Application_of_principal_component_analy.pdf)                                                              | R.N. Iyengar                                     | Proc. Indian Acad. Sci. (Earth Planet. Sci.) 100.2  |
| 82  | 1991 | Engineering   | [**Rocking response of rectangular rigid blocks under random noise base excitations**](../assets/cached_papers/rni/Rocking_response_of_rectangular_rigid_bl.pdf)                                                               | R.N. Iyengar                                     | Int. J. Non-Linear Mechanics 26.4                   |
| 83  | 1986 | Engineering   | [**A nonlinear system under combined periodic and random excitation**](../assets/cached_papers/rni/A_nonlinear_system_under_combined_period.pdf)                                                                               | R.N. Iyengar                                     | Journal of Statistical Physics, 44.5/6              |
| 84  | 1980 | Rainfall      | [**Cluster analysis of rainfall stations of the Indian peninsula**](../assets/cached_papers/rni/Cluster_analysis_of_rainfall_stations_of.pdf)                                                                                  | Sulochana Gadgil, R.N. Iyengar                   | Quart. J. R. Met. Soc. 106                          |
| 85  | 1975 | Engineering   | [**Random vibration of a second order non linear elastic system**](../assets/cached_papers/rni/Random_vibration_of_a_second_order_non_l.pdf)                                                                                   | R.N. Iyengar                                     | Journal of Sound and Vibration 40.2                 |
| 86  | 1971 | Earth Science | [**Effect of self weight and vertical acceleration on the behaviour of tall structures during earthquake**](../assets/cached_papers/rni/Effect_of_self_weight_and_vertical_accel.pdf)                                          | R.N. Iyengar, M. Shinozuka                       | Earthquake Engineering and Structural Dynamics 1    |

<div style="margin-top: 40px; border-top: 1px solid #eee; padding-top: 20px; font-size: 0.9em; color: #666;">
  <!-- <strong>Offline Access:</strong> <a href="https://drive.google.com/file/d/1Pp16SIilMRkPFryYLAyZr4TlTQUh2aP9/view?usp=sharing" target="_blank">Download complete collection of papers</a> (ZIP, ~55MB) -->
</div>

[← Back to Profile](/people/)

<script>
(function () {
  // Allowlist of accepted pd_base origins to prevent arbitrary script injection.
  var ALLOWED_BASES = [
    "https://patra-darpan.netlify.app",
    "http://localhost:8888",
    "http://127.0.0.1:8888"
  ];
  var PROD_BASE = "https://patra-darpan.netlify.app";

  var rawBase = new URLSearchParams(window.location.search).get("pd_base") || "";
  // Normalise: strip trailing slash, then validate against allowlist.
  rawBase = rawBase.replace(/\/$/, "");
  var pdBase = ALLOWED_BASES.indexOf(rawBase) !== -1 ? rawBase : PROD_BASE;

  // Register the listener BEFORE injecting the script tag so the event
  // cannot fire before we are ready (even though async scripts fire after
  // the current task, this keeps the order explicit).
  window.addEventListener("patra-darpan:p60-ready", function (evt) {
    var data = evt.detail;
    if (!data || !Array.isArray(data.rows) || data.rows.length === 0) return;

    var validRows = data.rows.filter(function (r) {
      return r && typeof r.title === "string" && r.title.trim() !== ""
                && typeof r.url   === "string" && r.url.trim()   !== "";
    });
    if (validRows.length === 0) return;

    var tbody = document.querySelector("table tbody");
    if (!tbody) return;

    var html = "";
    validRows.forEach(function (r, idx) {
      var year     = r.year     || "";
      var category = r.category || "";
      var author   = r.author   || "";
      var source   = r.source   || "";
      var kind     = r.content_kind || "paper";
      
      var titleCell = "<a href=\"" + r.url + "\" target=\"_blank\"><strong>"
                    + escHtml(r.title) + "</strong></a>";
      html += "<tr data-kind=\"" + escHtml(kind) + "\">"
            + "<td></td>" // Placeholder for # column, filled by applyFilters
            + "<td>" + escHtml(year)     + "</td>"
            + "<td>" + escHtml(category) + "</td>"
            + "<td>" + titleCell         + "</td>"
            + "<td>" + escHtml(author)   + "</td>"
            + "<td>" + escHtml(source)   + "</td>"
            + "</tr>";
    });
    tbody.innerHTML = html;
    
    // Show filter container and run initial filter
    document.getElementById("filterContainer").style.display = "flex";
    applyFilters();
  });

  function escHtml(str) {
    return String(str)
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  // Initialize filters from URL or defaults
  var params = new URLSearchParams(window.location.search);
  var kindParam = params.get("kind");
  if (kindParam) {
    var kinds = kindParam.split(",");
    document.getElementById("filterPaper").checked = kinds.includes("paper") || kinds.includes("all");
    document.getElementById("filterArticle").checked = kinds.includes("article") || kinds.includes("all");
  } else {
    document.getElementById("filterPaper").checked = true;
    document.getElementById("filterArticle").checked = false;
  }

  // Inject the script tag asynchronously
  var s = document.createElement("script");
  s.async = true;
  s.src   = pdBase + "/assets/js/p60.js";
  document.head.appendChild(s);
})();
</script>
