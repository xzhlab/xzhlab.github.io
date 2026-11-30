---
permalink: /

title: ""
#excerpt: "About me"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---
<!-- ==================== Photo Slideshow ==================== -->
<div class="home-slideshow">

  <!-- Slides -->
  <div class="home-slide active">
    <img src="/images/s11.png" alt="Research and Lab">
  </div>

  <div class="home-slide">
    <img src="/images/s2.png" alt="Research and Lab">
  </div>

  <div class="home-slide">
    <img src="/images/s3.png" alt="Research and Lab">
  </div>

  <div class="home-slide">
    <img src="/images/s7.png" alt="Research and Lab">
  </div>

  <div class="home-slide">
    <img src="/images/s5.png" alt="Research and Lab">
  </div>

  <div class="home-slide">
    <img src="/images/s6.png" alt="Research and Lab">
  </div>


  <!-- Previous / Next buttons -->
  <button class="slide-prev" onclick="changeHomeSlide(-1)">&#10094;</button>
  <button class="slide-next" onclick="changeHomeSlide(1)">&#10095;</button>


  <!-- Six dots -->
  <div class="slide-dots">
    <span class="slide-dot active" onclick="showHomeSlide(0)"></span>
    <span class="slide-dot" onclick="showHomeSlide(1)"></span>
    <span class="slide-dot" onclick="showHomeSlide(2)"></span>
    <span class="slide-dot" onclick="showHomeSlide(3)"></span>
    <span class="slide-dot" onclick="showHomeSlide(4)"></span>
    <span class="slide-dot" onclick="showHomeSlide(5)"></span>
  </div>

</div>


<!-- ==================== Welcome Bar ==================== -->

<div class="welcome-navigation">
  <span><strong>Welcome</strong></span>
</div>


<style>

/* ==================== Slideshow ==================== */

.home-slideshow {
  width: 100%;
  height: 240px;
  position: relative;
  overflow: hidden;

  margin-bottom: 0;

  border-radius: 4px 4px 0 0;

  background: #f5f5f5;
}


/* ==================== Slides ==================== */

.home-slide {
  position: absolute;

  width: 100%;
  height: 100%;

  top: 0;
  left: 0;

  opacity: 0;

  transition: opacity 1.2s ease-in-out;
}

.home-slide.active {
  opacity: 1;
}

.home-slide img {
  width: 100%;
  height: 100%;

  object-fit: cover;

  display: block;
}


/* ==================== Navigation Buttons ==================== */

.slide-prev,
.slide-next {
  position: absolute;

  top: 50%;

  transform: translateY(-50%);

  width: 42px;
  height: 42px;

  border: none;

  border-radius: 50%;

  background: rgba(0, 0, 0, 0.35);

  color: white;

  font-size: 22px;

  line-height: 42px;

  text-align: center;

  cursor: pointer;

  opacity: 0;

  transition: opacity 0.3s ease;
}

.home-slideshow:hover .slide-prev,
.home-slideshow:hover .slide-next {
  opacity: 1;
}

.slide-prev {
  left: 18px;
}

.slide-next {
  right: 18px;
}

.slide-prev:hover,
.slide-next:hover {
  background: rgba(0, 0, 0, 0.65);
}


/* ==================== Dots ==================== */

.slide-dots {
  position: absolute;

  bottom: 15px;
  left: 0;

  width: 100%;

  text-align: center;
}

.slide-dot {
  display: inline-block;

  width: 8px;
  height: 8px;

  margin: 0 5px;

  border-radius: 50%;

  background: rgba(255, 255, 255, 0.65);

  cursor: pointer;

  transition: all 0.3s ease;
}

.slide-dot.active {
  width: 22px;

  border-radius: 5px;

  background: white;
}


/* ==================== Welcome Bar ==================== */

.welcome-navigation {
  width: 100%;
  height: 36px;

  background: #444444;

  display: flex;

  align-items: center;

  justify-content: flex-end;

  margin-top: 0;

  margin-bottom: 30px;

  border-radius: 0 0 4px 4px;
}

.welcome-navigation span {
  color: #ffffff;

  font-size: 20px;

  font-weight: 500;

  padding-right: 25px;
}


/* ==================== Mobile ==================== */

@media screen and (max-width: 768px) {

  .home-slideshow {
    height: 180px;
  }

  .slide-prev,
  .slide-next {
    width: 34px;
    height: 34px;

    font-size: 18px;

    line-height: 34px;
  }

  .welcome-navigation {
    height: 46px;
  }

  .welcome-navigation span {
    font-size: 16px;

    padding-right: 18px;
  }

}

</style>


<script>

let currentHomeSlide = 0;
let homeSlideTimer;


/* ==================== Show Slide ==================== */

function showHomeSlide(index) {

  const slides = document.querySelectorAll(".home-slide");
  const dots = document.querySelectorAll(".slide-dot");

  if (!slides.length) return;

  slides.forEach(function(slide) {
    slide.classList.remove("active");
  });

  dots.forEach(function(dot) {
    dot.classList.remove("active");
  });

  currentHomeSlide = index;

  slides[currentHomeSlide].classList.add("active");

  dots[currentHomeSlide].classList.add("active");
}


/* ==================== Previous / Next ==================== */

function changeHomeSlide(direction) {

  const slides = document.querySelectorAll(".home-slide");

  currentHomeSlide += direction;

  if (currentHomeSlide >= slides.length) {
    currentHomeSlide = 0;
  }

  if (currentHomeSlide < 0) {
    currentHomeSlide = slides.length - 1;
  }

  showHomeSlide(currentHomeSlide);

  restartHomeSlideTimer();
}


/* ==================== Automatic Slideshow ==================== */

function restartHomeSlideTimer() {

  clearInterval(homeSlideTimer);

  homeSlideTimer = setInterval(function() {

    currentHomeSlide++;

    const slides = document.querySelectorAll(".home-slide");

    if (currentHomeSlide >= slides.length) {
      currentHomeSlide = 0;
    }

    showHomeSlide(currentHomeSlide);

  }, 5000);

}


/* ==================== Start ==================== */

document.addEventListener("DOMContentLoaded", function() {

  showHomeSlide(0);

  restartHomeSlideTimer();

});

</script>


<!-- 
==================== Welcome ==================== 

<tr>
  <td style="width: 100%; border: none; vertical-align: top; text-align: right;">
    <strong style="font-size: 22px; color: #000080;">
      Welcome
    </strong>
  </td>
</tr>

-->


<!--
<tr>
      <td style="width: 100%; border: none; vertical-align: top; text-align: right;"><strong style="font-size: 22px; color: #000080;">Welcome</strong><br>
      </td>
</tr>
-->


<div style="text-align: left; font-size: 18px;">
  <i style="display: block; margin: 30px 0 50px 0;">
    Our lab aims to uncover the fundamental physics mechanisms in nature. We conduct state-of-the-art research in computational physics and related. We value a wide diversity of views and interdisciplinary thoughts that brings fresh thinking into the understanding of nature.  
  </i>
</div>
 
 
___
<!--/* ==================== Lab News ==================== */ -->

<div style="width: 100%; overflow-x: auto;">
  <table style="width: 100%; font-size: 17px; border-collapse: collapse; border: none;">
    <tr>
      <td style="color: #000080; font-size: 20px; width: 20%; border: none; vertical-align: top; text-align: right;"><strong>Lab News</strong></td>
     </tr>


<!--/* ==================== Nov 2026 ==================== */-->
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Nov 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Zhengwang</i></strong> attends the <em>24th Advanced Ceramics Branch of The Chinese Ceramic Society</em> at <em>Tai'an, Shandong</em>.</td>
    </tr>
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/z11.png" alt="5" style="width: 228px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/z112.png" alt="5" style="width: 228px; height: 145px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">    
  </td>
</tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> is invited as the <strong>Leading Guest Editor</strong> with <strong><i>Linghu</i></strong> of the Special Issue &lt;<i>Two-Dimensional Materials and Emerging Applications</i>&gt; for <i>Inorganics</i>. <a href="https://www.mdpi.com/journal/inorganics/special_issues/UX52G1ZS4K" target="_blank">More</a></td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/2d.png" alt="5" style="width: 115px; height: 153px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
  </td>
</tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> gets the work <em>Mechanistic insights into the weakly temperature-dependent thermal conductivity of La2Zr2O7 crystals through quartic anharmonic renormalization</em> published on <strong><span style="color: #1488b8;"><em>Phys. Chem. Chem. Phys.</em></span></strong>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/pccp.png" alt="5" style="width: 115px; height: 153px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>
<!--/* ==================== Oct 2026 ==================== */-->
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Oct 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> attends the <em>CPS Fall meeting 2026</em>, <em>Changsha</em>.</td>
    </tr>



<!--/* ==================== Sep 2026 ==================== */-->
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Sep 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Zhengwang</i></strong> and <strong><i>Xuezhi</i></strong>, et al. publish our work <em>Dynamic capture of cracks propagation behavior and thermal transport within high entropy ceramics under elevated thermal stress field</em> on <strong><span style="color: #1488b8;"><em>Ceramics International</em></span></strong>.</td>
    </tr>
  
    
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/CI.png" alt="5" style="width: 115px; height: 153px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;">Both of <strong><i>Zhengwang</i></strong> and <strong><i>Yuyang</i></strong> win the <em>Graduate scholarship</em>. Congrats!</td>
    </tr>


<!--/* ==================== Aug 2026 ==================== */-->


 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Aug 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> receives the grant from <strong><span style="color: #1488b8;">NSFC</span></strong>. Way to go!</td>
    </tr>


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> is invited as the <strong>Leading Guest Editor</strong> with <strong><i>Junwei</i></strong> of the Special Issue &lt;<i>Computational Design and Thermal Performance of Ceramic Materials</i>&gt; for <i>Ceramics</i>. <a href="https://www.mdpi.com/journal/ceramics/special_issues/UX8DBM5581" target="_blank">More</a></td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/mdpice.png" alt="5" style="width: 168px; height: 180px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> receives a funding from <i><strong><span style="color: #1488b8;">Natural Science Basic Research Program of Shaanxi Province</span></strong></i>. </td>
    </tr>
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> signs a project with <i>XI Co.</i></td>
    </tr>
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> joins as <strong>Early-Career Editorial Board Member</strong> of <i>Digest Journal of Nanomaterials and Biostructures</i>. </td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/djnb1.png" alt="5" style="width: 200px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>

<!--/* ==================== Jul 2026 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jul 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yuyang Kuang</i></strong> joins our lab pursuing his Master's degree. Welcome aboard! </td>
    </tr>
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Mingxuan Li</i></strong> joins our lab for undergraduate internship. Welcome! </td>
    </tr>

<!--/* ==================== Jun 2026 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jun 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> attends <em>The 8th National Young Scholars Academic Exchange Conference on Solid State Ionics</em> at <em>Qingdao</em>. </td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> and <strong><i>Tianjun</i></strong>, et al. publish the <em>Self-driven near-Infrared photodetector based on WTe2/PdS2 two-dimensional heterostructure with ultra-high polarization sensitivity</em> on <em>Surfaces and Interfaces</em>.</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> and <strong><i>Xuezhi</i></strong> research work on <em>Revisiting phonon thermal transport in penta-graphene</em> is reported by <strong>GPUMD&NEP official account</strong>. <a href="https://mp.weixin.qq.com/s/Kj-Ul1wVFRMfPZv3Mw9Jzg" target="_blank">More</a></td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> gets the work <em>Revisiting phonon thermal transport in perovskite CsPbBr3 crystals: critical role of temperature-dependent quartic anharmonicity</em> published on <strong><span style="color: #1488b8;"><em>Applied Physics Letters</em></span></strong>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/apl.png" alt="5" style="width: 115px; height: 153px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>

<!--/* ==================== May 2026 ==================== */-->


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">May 2026</td>
      <td style="border: none; word-wrap: break-word;"><i>Fv v1.0</i> is released. </td>
    </tr>
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yifan</i></strong> visits the lab. </td>
    </tr>
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/yf1.png" alt="5" style="width: 188px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
 
  </td>
</tr>

<!--/* ==================== Apr 2026 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Apr 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yazhi</i></strong> and <strong><i>Jiajun</i></strong> attend <em>AI+ Materials</em> at <em>Guangzhou</em>.</td>
    </tr>
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/lhyz2.png" alt="5" style="width: 208px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/lhyz.png" alt="5" style="width: 208px; height: 145px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">    
  </td>
</tr>


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yazhi</i></strong> recieves a funding from <i>SAFS</i>. Congrats!</td>
    </tr>

<!--/* ==================== Mar 2026 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Mar 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> attends <em>IEEE ICAIM 2026</em> at <em>Changsha</em>.</td>
    </tr>
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/lh330.png" alt="5" style="width: 220px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
      </td>
</tr>


    
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Dr. Yazhi Xu</i></strong> joins the lab as our Co-PI. Welcome!</td>
    </tr>

<!--/* ==================== Feb 2026 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Feb 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> gets the work <em>Revisiting phonon thermal transport in penta-graphene via a machine-learning potential-driven large-scale molecular dynamics simulation</em> published on <em>Computational Materials Science</em>.</td>
    </tr>


<!--/* ==================== Jan 2026 ==================== */-->
    
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jan 2026</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> signs an industry-sponsored project with <i>D. Co</i>. </td>
    </tr>

<!--/* ==================== Dec 2025 ==================== */-->


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Dec 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Dr. Linghu</i></strong> is appointed as an <strong><i>associate professor</i></strong> in physics. Congrats！</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> is enrolled as a <strong><i>Visiting scholar</i></strong> of <i>I-Habor, Xi'an Jiaotong University</i>. And <strong><i>Zhengwang</i></strong> is enrolled as a <strong><i>Jointly trained graduates</i></strong> with <i>XJTU</i>.</td>
    </tr>
    
<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yifan</i></strong> launches the <i>All Good Project</i>.</td>
    </tr>

<!--/* ==================== Nov 2025 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Nov 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> is invited to give a talk at <em>IWMM 2025</em> at <em>Shaanxi University of Science & Technology, Xi'an</em>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/iwmm.png" alt="5" style="width: 220px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/xzwlw.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Zhengwang, Zhihao, Isha, Beijie and Simiao</i></strong> give their research reports at group meeting.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/mt1.png" alt="5" style="width: 228px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/mt3.png" alt="5" style="width: 228px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
  </td>
</tr>


<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Simiao Yan</i></strong> joins our lab for undergraduate internship. Welcome!</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Lei</i></strong> and <strong><i>Yifan</i></strong> launch the <i>TS</i> software v1.0.</td>
    </tr>

<!--/* ==================== Oct 2025 ==================== */-->

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Oct 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yifan</i></strong> is invited as the session chair of <em>Asymmetric U-Net with Gaussian Splatting for Single-View 3D Reconstruction (I)</em> at <em>IEEE SMC 2025, Vienna, Austria</em>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/yfeu.png" alt="5" style="width: 220px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/xzwlw.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <strong><i>Prof. Kefu Yi</i></strong> at <em>Changsha University of Science & Technology, Changsha</em>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/kfy.png" alt="5" style="width: 220px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/xzwlw.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>





 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Sep 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> and <strong><i>Jiajun</i></strong> attend <em>CPS Fall meeting 2025</em>, <em>Harbin</em>.</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/lhh.png" alt="5" style="width: 220px; height: 145px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/xzwlw.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>



 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> gets the work <em>Synergistically Enhanced Thermophysical and Mechanical Properties of La2(Hf1‒xCex)2O7 for Thermal Barrier Coatings</em> published on <em>Ceramics International</em>.</td>
    </tr>

 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> is selected by the editor as a potential reviewer for <strong><em><span style="color: #4682b4;">Nature Communications</span></em></strong>.</td>
    </tr>


 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Aug 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> and <strong><i>Zhengwang</i></strong> get the paper <em>An atomic perspective of crack propagation under thermal stress field at high temperature in biphase high-entropy coupled ceramics composites</em> published on <em>Materials Today Communications</em>.</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <strong><i>Dr. Lu Wang</i></strong> at <em>College of Pharmacy, the University of Michigan, Ann Arbor, MI, United States</em>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/xzwlw.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/muc.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
  </td>
</tr>





 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jul 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Zhengwang</i></strong> wins the <strong><i>Outstanding Award</i></strong> from <em>The Academic Forum on Frontiers of Basic Disciplines and Innovation in Interdisciplinary Studies</em>!</td>
    </tr>


 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> give invited talks<span style="color: #eac04b;"></span> at <em>CMC 2025, Xiamen.</em></td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/cmc251.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/cmc25.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
  </td>
</tr>





 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jun 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xinying Quan</i></strong>, <strong><i>Haoran Zhang</i></strong> and <strong><i>Xiaona Sun</i></strong> join our lab for undergraduate internship. Welcome!</td>
    </tr>


 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yousra</i></strong> gives a talk on <i>Dimension</i>, and <strong><i>Isha</i></strong> gives a talk on <i>Quantum Entanglement</i> to the undergraduates from Physics Department. Excellent Job!</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/yo1.png" alt="5" style="width: 180px; height: 135px; margin: 7px 8px 4px 0;; display: inline-block; vertical-align: top; border-radius: 6px;">
    <img src="../images/tu2.png" alt="5" style="width: 180px; height: 135px; margin: 7px 8px 4px 0;; display: inline-block; vertical-align: top; border-radius: 6px;">
    <img src="../images/tu1.png" alt="5" style="width: 185px; height: 135px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 6px;">
  </td>
</tr>



 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">May 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Junwei</i></strong> recieves a funding from <i>Natural Science Basic Research Program of Shaanxi Province<span style="color: #6eb9c7;"></span></i>.</td>
    </tr>

 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> gives a lecture at <i>Yanshan University, Qinhuangdao</i>. </td>
    </tr>

   <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> recieves a funding from <i>Fundamental Research Funds for the Central Universities<span style="color: #99d7d1;"></span></i>. </td>
    </tr>



 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Apr 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Yifan</i></strong> and <strong><i>Jianlin</i></strong> release <em>RM software</em> v1.0.</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Zhengwang</i></strong> and <strong><i>Xuezhi</i></strong> attend <em>the 9th National Congress of Magnetic Materials and Devices</em> at <em>Nanjing</em>. <strong><i>Xuezhi</i></strong> is invited as a committee member on <em>the Forum of Condensed Matter Physics.</em></td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <strong><i>Prof. Yusheng Wang</i></strong> at <em>Nanjing University of Information Science & Technology, Nanjing</em>.</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/wys.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/wys.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>




<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> visit <strong><i>Prof. Songrui Wei</i></strong> at <em>Shenzhen University, Shenzhen</em>.</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/wsr1.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <!--<img src="../images/wsr1.png" alt="5" style="width: 220px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">-->
  </td>
</tr>



 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajie Zhang</i></strong>, <strong><i>Zhihao Zhou</i></strong>, <strong><i>Tianjun Wen</i></strong>, <strong><i>Zidong Liang</i></strong>, <strong><i>Isha Abdulai Turay</i></strong> and <strong><i>Yousra El Mouloudi</i></strong> join our lab for undergraduate internship. Welcome!</td>
    </tr>

    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Mar 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Dr. Lu Wang</i></strong> joins our lab as a research associate from <em>The University of Michigan, MI, United States</em>. Welcome!</td>
    </tr>
    
 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits the <em><strong><span style="color: #3b974b;">NVIDIA GPU Education Center</span></strong></em> and <em><strong><span style="color: #3b974b;">NVIDIA CUDA Teaching Center</span></strong></em> with <strong><i>Yifan</i></strong> at <em>Southwest Petroleum University, Chengdu.</em></td>
    </tr>



<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/nv1.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
   
  </td>
</tr>





      
    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Feb 2025</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <em>The University of Virginia<span style="color: #e28718;"></span>, VA, United States</em>.</td>
    </tr>



<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/uva.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
   
  </td>
</tr>

    
    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Beijie Hu</i></strong>, <strong><i>Xuan Zeng</i></strong> and <strong><i>Ssegawa Raymond Mark</i></strong> join our lab for undergraduate internship. Welcome!</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jan 2025</td>
      <td style="border: none; word-wrap: break-word;"> <strong><i>Zhengwang</i></strong> and <strong><i>Jiajun</i></strong> have the paper <em>A highly polarization-sensitive near-infrared photodetector based on two-dimensional germanane/a-CdS heterostructure</em> got published on <em>2D Materials</em>.</td> 
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Dec 2024</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> receives a grant from <strong><span style="color: #1488b8;">NSFC</span></strong>. The <strong>THIRD ONE</strong>! </td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Nov 2024</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> signs an industry-sponsored project with <em>Lin Corp</em>.</td>
    </tr>


    
    <tr>
     <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Oct 2024</td>
     <td style="border: none;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> are invited to give a talk at <em>CPS Fall Meeting 2024, Haikou.</em></td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> attends <em><span style="color: #20b2aa;">School and Workshop on Frontiers of Nanomechanics</span></em> hosted by <strong>the Abdus Salam International Centre for Theoretical Physics <span style="color: #0091cc;">(ICTP)</span></strong> at <em>Trieste, Italy</em>. <a href="https://indico.ictp.it/event/10507/" target="_blank">More</a></td>
    </tr>

    
<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/Ita.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    <img src="../images/Ita2.png" alt="5" style="width: 225px; height: 155px; margin: 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
  </td>
</tr>



    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Sep 2024</td>
      <td style="border: none;"><strong><i>Zhengwang Chen</i></strong> joins our lab as a master student. Welcome aboard!</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Aug 2024</td>
      <td style="border: none;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> give invited talks<span style="color: #eac04b;"></span> at <em>the 2nd World Materials Conference, Guangzhou</em>.</td>
    </tr>

<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <em>Tsinghua University<span style="color: #b525e8;"></span>, Beijing</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Jul 2024</td>
      <td style="border: none;"> <strong><i>Junwei</i></strong> has his work <em>Dual-channel phonon transport leads to low thermal conductivity in pyrochlore La2Hf2O7</em> got published on <em>Ceramics International</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Dec 2023</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> visits <em>Cornell University<span style="color: #c83215;"></span>, NY, United States</em>.</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/cor.png" alt="5" style="width: 220px; height: 155px; margin: 7px 8px 7px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
   
  </td>
</tr>



  <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Oct 2023</td>
      <td style="border: none; word-wrap: break-word;"> <strong><i>Yifan</i></strong> has his work <em>Four-phonon scattering significantly reduces the predicted lattice thermal conductivity in penta-graphene: A machine learning-assisted investigation</em> published on <em>Computational Materials Science</em>. </td> 
    </tr>
    
     <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Sep 2023</td>
      <td style="border: none; word-wrap: break-word;"> <strong><i>Wenjie</i></strong> and <strong><i>Junwei</i></strong> has the work <em>Thermal transport properties and lattice vibration modes in crystalline and amorphous LaMgAl11O19</em> published on <em>Journal of Alloys and Compounds</em>. </td> 
    </tr>

    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jun 2023</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> attends <em>the 11th International Conference on Materials for Advanced Technologies, Singapore</em>.</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/lh3.png" alt="5" style="width: 228px; height: 150px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>



    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Mar 2023</td>
      <td style="border: none;"> <strong><i>Jiajun</i></strong> has her work <em>Computational prediction of stable semiconducting Zn-C binary compounds</em> got published on <em>Materials Science in Semiconductor Processing</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> has a publication <em>Mechanism of amorphous-like thermal conductivityin binary oxide Yb3TaO7</em> on <em>Acta Physica Sinica</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Jan 2023</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> gets the work <em>Mechanism of crack propagation in penta-graphene</em> published on <em>Vacuum</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Nov 2022</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> gets a paper <em>Effect of yttria on thermal transport and vibrational modes in yttria-stabilized hafnia</em> published on <em>Ceramics International</em>.</td>
    </tr>

    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Sep 2022</td>
      <td style="border: none;"><strong><i>Junwei</i></strong> gets his work <em>Fluctuating bonding leads to glass-like thermal conductivity in perovskite rare-earth tantalates</em> published on <strong><em><span style="color: #4682b4;">Acta Materialia</span></em></strong>. Congratulations!</td>
    </tr>

<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/acta.png" alt="5" style="width: 115px; height: 153px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>


    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Aug 2022</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> receives the second grant from <strong><span style="color: #1488b8;">NSFC</span></strong>. </td>
    </tr>

 <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Jun 2022</td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Xuezhi</i></strong> recieves the second funding from <i>Fundamental Research Funds for the Central Universities<span style="color: #99d7d1;"></span></i>. </td>
    </tr>

    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Mar 2022</td>
      <td style="border: none;"><strong><i>Junwei</i></strong> gets his work <em>Ultralow oxygen ion diffusivity in pyrochlore-type La2(Zr0.7Ce0.3)2O7</em> published on <em>Journal of Materials Science & Technology</em>.</td>
    </tr>

    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Jan 2022</td>
      <td style="border: none;"><strong><i>Junwei</i></strong> gets his work <em>Thermal transport property in pyrochlore-type and fluorite-type A2B2O7 oxides by molecular dynamics simulation</em> published on <em>International Journal of Heat and Mass Transfer</em>.</td>
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Mar 2021</td>
      <td style="border: none; word-wrap: break-word;"> <strong><i>Junwei</i></strong> has his paper <em>Outstanding sintering resistance in pyrochlore-type La2(Zr0.7Ce0.3)2O7 for thermal barrier coatings material</em> got published on <em>Ceramics International.</em></td> 
    </tr>
    
     <tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;">Sep 2020</td>
      <td style="border: none; word-wrap: break-word;"> <strong><i>Xuezhi</i></strong> has two paper <em>The effects of interface layer in LZ/YSZ coupled system during thermal transportation at elevated temperatures: A molecular dynamics simulation study</em> and <em>Porous effects on heat transfer and ions distribution in YSZ using molecular dynamics simulation</em> got published on <em>Chemical Physics Letters.</em></td> 
    </tr>
    
    <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Mar 2020</td>
      <td style="border: none;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> both get supports from <i>Natural Science Basic Research Program of Shaanxi Province<span style="color: #6eb9c7;"></span></i>. </td>
    </tr>
    
      <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Jan 2020</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> visits <em>The University of Tulsa<span style="color: #1488b8;"></span>, OK, United States</em>.</td>
    </tr>


<tr>
  <td style="border: none;"></td>
  <td style="border: none; text-align: left;">
    <img src="../images/tu.png" alt="5" style="width: 228px; height: 155px; margin: 7px 8px 4px 0; display: inline-block; vertical-align: top; border-radius: 8px;">
    
  </td>
</tr>





<tr>
      <td style="color: #7a2b2b; width: 20%; border: none; vertical-align: top; text-align: right;"></td>
      <td style="border: none; word-wrap: break-word;"><strong><i>Jiajun</i></strong> and <strong><i>Xuezhi</i></strong> recieve fundings from <i>Fundamental Research Funds for the Central Universities<span style="color: #99d7d1;"></span></i>. </td>
    </tr>
    
     <tr>
      <td style="color: #7a2b2b; border: none; vertical-align: top; text-align: right;">Oct 2019</td>
      <td style="border: none;"><strong><i>Xuezhi</i></strong> receives a grant from <strong><span style="color: #1488b8;">NSFC</span></strong>. The <strong>FIRST ONE</strong>! </td>
    </tr>
    
  </table>
</div>


---
<div style="text-align: center; font-size: 18px; color: #7a2b2b;">
  <i style="display: block; margin: 80px 0 0px 0;">
    We do something new.
  </i>
</div>

