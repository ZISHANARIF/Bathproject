/* ***********************about us section************************************* */

.about-section {
    background: var(--bg2-color);
}

.img-container img {
    aspect-ratio: 1/1;
    object-fit: cover;
    height: 100%;
    width: 100%;
}

/* General Container for About Section */
.aboutleft {
    background-color: var(--bg1-color);
    padding: 2rem 1rem;
    border-radius: 0.5rem;
    box-sizing: border-box;
}

/* Solution Banner Styling */
.solution-banner {
    background-color: var(--primary-color);
    color: #fff;
    padding: 1rem 2rem;
    border-top-left-radius: 10px;
    border-top-right-radius: 10px;
    font-weight: 500;
    font-size: var(--para-size);
    text-align: center;
    display: inline-block;
    width: 100%;
    box-sizing: border-box;
    margin-bottom: 20px;
}

/* Feature Item Styling */
.feature-item {
    display: flex;
    align-items: center;
    margin-bottom: 1.25rem;
    /* Consistent space between items */
}

.feature-item .icon-wrapper {
    flex-shrink: 0;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 1.5rem;
    /* Increased margin for better separation */
}

.feature-item .icon-wrapper svg {
    color: var(--primary-color);
    /* box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5); */


}

.feature-item .feature-title {
    font-weight: 700;
    font-size: var(--para-size);
    margin-bottom: 0.5rem;
    color: var(--heading-color);
}

.feature-item .feature-text {
    color: var(--para-color);
    font-size: var(--para-size);
    line-height: 1.5;
}




.testimonial-card {
    background-color: var(--bg1-color);
    border: none;
    border-radius: 1rem;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
}

.testimonial-card .card-body {
    padding: 2rem;
}

.testimonial-card .quote-text {
    color: var(--heading-color);
    font-size: var(--heading-size);
    line-height: 1.6;
}




/* *******************our products section********************************* */

.services-section {
    background-color: var(--bg1-color);
}


.custom-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    border-radius: var(--radius);
    background-color: var(--bg2-color);

}

.card-footer {
    background-color: var(--bg2-color) !important;
}

.custom-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.1) !important;
}

.img-ratio {
    position: relative;
    width: 100%;
    padding-top: 100%;
    overflow: hidden;

}


.img-ratio img {
    aspect-ratio: 1 / 1;
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: auto;
    object-fit: cover;
}


.card-img-container {
    overflow: hidden;
}

.card-img-top-custom {
    transition: transform 0.4s ease;
}

.custom-card:hover .card-img-top-custom {
    transform: scale(1.05);
}


.link-custom {
    color: var(--btn-color2);
    font-size: var(--para-size);
}

.link-custom svg {
    color: var(--primary-color);
}

.link-custom:hover {
    color: var(--hover-color2);
}

.card-title {
    position: relative;
    display: inline-block;
    padding-bottom: 10px;
    margin-bottom: 12px;

    text-decoration: none;
    display: -webkit-box;
    -webkit-line-clamp: 1;
    -webkit-box-orient: vertical;
    overflow: hidden;
    font-size: var(--heading-size);
    font-weight: 600;
    color: var(--heading-color);
    margin: 0 0 8px;
    display: block;
}

.card-title::before {
    content: "";
    position: absolute;
    left: 0;
    bottom: 0;
    /* align dot right under text */
    height: 10px;
    width: 10px;
    border-radius: 50%;
    background: var(--primary-color);
}

.card-title::after {
    content: "";
    position: absolute;
    left: 10px;
    /* line starts after the dot */
    bottom: 3px;
    /* visually centered with dot */
    width: calc(100% - 12px);
    height: 2px;
    background: var(--primary-color);
}



.card-text {
    font-size: var(--para-size);

    color: var(--para-color);
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}


.card-title-link {
    text-decoration: none;
}

.card-title:hover {
    color: var(--hover-color2);
}




/* ********************matrix sectio code******************************* */
/* --- Main Section with Background --- */
.hero-with-form-section {
    background: var(--dark-overlay-gradient),
        url('https://images.pexels.com/photos/1105754/pexels-photo-1105754.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1') no-repeat center center;
    background-size: cover;


    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

@media (max-width: 991.98px) {
    .hero-with-form-section {
        padding: 3rem 0;
    }
}



.hero-content .hero-main-heading {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--white);
    line-height: 1.6;
    margin-bottom: 3.5rem;
    text-transform: uppercase;
}

/* --- Left Side: Statistics --- */
.stat-item {
    text-align: left;
    padding: 0 1rem;
    margin-bottom: 2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
}

.stat-item .icon-wrapper svg {
    color: var(--white);
    opacity: 0.9;
}

.stat-item .stat-number {
    font-size: var(--title-size);
    font-weight: 700;
    color: var(--white);
    line-height: 1;
}

.stat-item .stat-label {
    font-size: var(--heading-size);
    color: var(--white);
    line-height: 1.6;
}

/* --- Right Side: Enquiry Form --- */
.enquiry-form-wrapper {
    background-color: var(--bg1-color);
    color: var(--heading-color);
    padding: 25px;
    border-radius: var(--radius);
}

@media (max-width: 991.98px) {
    .enquiry-form-wrapper {
        margin-top: 3rem;
    }
}

.enquiry-form-wrapper .form-heading {
    font-size: var(--heading2-size);
    font-weight: 600;
    color: var(--primary-color);
}

.enquiry-form-wrapper .form-subheading {
    color: var(--para-color);
    margin-bottom: 1rem;
}

.form-control,
.input-group-text {
    border: 1px solid var(--border-light);
    padding: 0.85rem 1rem;
    transition: border-color 0.3s ease;
}

.form-control:focus {
    border-color: var(--secondary-color);
    box-shadow: 0 0 0 0.2rem rgba(229, 109, 72, 0.25);
}



/* ********************why choose us section code******************** */


.why-choose-us-section {
    position: relative;
    background:
        url('https://html.themewant.com/elever/assets/images/service/12.jpg') no-repeat center center;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    overflow: hidden;
}

.image-wrapperA {
    position: relative;
    padding: 1rem;
    /* Creates the inset frame effect */

    border-radius: var(--radius);
    width: 100%;
}

.image-wrapperA img {
    aspect-ratio: 4/3;
    width: 100%;
    height: auto;
    border-radius: var(--radius);
}

/* The building graphic effect */
.image-wrapperA::before {
    content: '';
    position: absolute;
    top: -10%;
    left: -20%;
    width: 50%;
    height: 120%;

    background-size: cover;
    background-repeat: no-repeat;
    opacity: 0.5;
    z-index: -1;
}

.text-contentA .subheadingA {
    color: var(--primary-color);
    font-weight: 600;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 0.5rem;
}

.text-contentA .headingA {
    color: var(--white);
    font-weight: 700;
    font-size: var(--title-size);
    margin-bottom: 2rem;
}

.feature-boxA {
    background-color: var(--secondary-color);
    padding: 2rem 1rem;
    text-align: center;
    border: 1px solid var(--topbar-color);
    border-radius: var(--radius);
    transition: transform 0.3s ease, border-color 0.3s ease;
    height: 100%;
}

.feature-boxA:hover {
    transform: translateY(-8px);
    border-color: var(--primary-color);
    background-color: var(--hover-color2);
}

.feature-boxA svg {

    color: var(--white);
    margin-bottom: 1rem;
}

.feature-boxA .labelA {
    color: var(--white);
    font-size: var(--para-size);
    font-weight: 500;
    margin-bottom: 0;
}


/* ****************************SEO CONTENT SECTION CODE****************** */

/* 2. Hero Section Background & Overlay */
.medical-hero-section {
    position: relative;
    background: var(--dark-overlay-gradient),url('https://images.unsplash.com/photo-1663256139088-c722b93af1b7?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTV8fHRvb2x8ZW58MHwyfDB8fHww&auto=format&fit=crop&q=60&w=600');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    /* Parallax-like effect */
}

.medical-hero-section::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    /* background-color: var(--dark-overlay-gradient); */

    z-index: 1;
}

.seo-image {
    aspect-ratio: 1 / 1;
    width: 100%;
    overflow: hidden;
}

.seo-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.scroll-hero h2 {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--white);
}

.scroll-hero p {
    font-size: var(--para-size);
    color: var(--white);
}

/* Ensure content is above the overlay */
.medical-hero-section .container {
    position: relative;
    z-index: 2;
}


.scrollable-box {
    background: var(--gradient1-color);
    padding: 2rem;
    border-radius: var(--radius);
    color: var(--white);
    max-height: 445px;
    overflow-y: auto;
    scrollbar-width: none;
}

.stats-heading{
    font-size: var(--heading-size);
    color: var(--white);
}
.scrollable-box h2,.scrollable-box h3 {
    font-size: var(--heading-size);
    font-weight: 600;
}



.scrollable-box p,.scrollable-box li,.scrollable-box ul {
    font-size: var(--para-size);
    line-height: 1.6;

}
.scrollable-box li, .scrollable-box ul{
    padding-left: 15px;
}




.scrollable-box::-webkit-scrollbar {
          
        }

        .scrollable-box::-webkit-scrollbar-track {
            background: rgba(0, 0, 0, 0.1);
            border-radius: 10px;
        }

        .scrollable-box::-webkit-scrollbar-thumb {
          
        }
        
        .scrollable-box::-webkit-scrollbar-thumb:hover {
            background-color: rgba(255, 255, 255, 0.7);
              width: 8px;

            border-radius: 10px;
            border: 2px solid transparent;
            background-clip: content-box;
        } 








/* *******************************blog section code***************************** */

.blog-sectionind {

    background-color: var(--bg2-color)
}





.blog-cardind {
    background-color: var(--bg1-color);

    border-radius: var(--radius);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    width: 100%;
    height: 100%;

    display: flex;
    flex-direction: column;
}

.blog-cardind:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.card-img-wrapperind {
    position: relative;
}

.card-img-wrapperind .card-img-topind {
    width: 100%;
    height: auto;

    aspect-ratio: 1/1;
    object-fit: cover;
}

.date-badgeind {
    position: absolute;
    top: 15px;
    right: 15px;
    background-color: var(--primary-color);
    color: var(--white);
    border-radius: var(--radius);
    padding: 8px 10px;
    text-align: center;
    font-weight: 600;
    font-size: 14px;
    line-height: 1.1;
}

.date-badgeind span {
    font-size: 18px;
    display: block;
}

.blog-card-bodyind {
    padding: 25px;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
}

.card-title-wrapperind {
    margin-bottom: 0.75rem;
}

.card-title-wrapperind .card-titleind {
    font-size: var(--heading-size);
    font-weight: 600;
    color: var(--heading-color);
    line-height: 1.3;
    overflow: hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    margin-bottom: 1px;

    -webkit-box-orient: vertical;
    text-decoration: none;
}

.card-titleind:hover {
    color: var(--hover-color2);

}


.card-text-wrapperind {
    flex-grow: 1;
    margin-bottom: 1rem;
}



.card-text-wrapperind .card-textind {
    color: var(--para-color);
    font-size: var(--para-size);
    line-height: 1.4;


    overflow: hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
}




/* ******************Project section code**************************************** */
.portfolio-section {

    background-color: var(--bg2-color);
}

.section-header {
    margin-bottom: 2rem;
}

.section-header .headingB {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--heading-color);
}

/* .section-header .subheadingB {
            max-width: 450px;
            font-weight: 500;

            font-size: var(--para-size);
            color: var(--para-color);
        } */

.portfolio-card {
    width: 100%;
    position: relative;
    border-radius: var(--radius);
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.07);
    transition: transform 0.3s ease;
}

.portfolio-card:hover {
    transform: translateY(-5px);
}

.portfolio-card .portfolio-image {
    aspect-ratio: 4/3;
    display: block;
    width: 100%;
    height: auto;
    transition: transform 0.4s ease;
}

.portfolio-card:hover .portfolio-image {
    transform: scale(1.05);
}

/* UPDATED CAPTION STYLES */
.portfolio-card .portfolio-caption {

    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    padding: 1.5rem;
    /* Gradient overlay for text readability */
    background: linear-gradient(to bottom, rgba(0, 0, 0, 0.7) 0%, rgba(0, 0, 0, 0) 60%, rgba(0, 0, 0, 0) 100%);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    opacity: 1;
    /* Hidden by default */
    transition: opacity 0.4s ease;
}


.portfolio-title {
    font-size: var(--heading-size);
    font-weight: 600;
    color: var(--white);
    margin-bottom: 0.25rem;
    text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
}

.portfolio-subtitle {
    font-size: var(--para-size);
    color: var(--white);
    margin-bottom: 0;
    text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
}

.portfolio-card .location-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 1rem;
    background-color: rgba(30, 30, 30, 0.7);
    backdrop-filter: blur(5px);
    color: var(--white);
    border-radius: 50rem;
    font-size: var(--para-size);
    font-weight: 500;

    align-self: flex-start;
}



/* *******************WORKING PROCESS SECTION CODE******************** */
.process-section {
    position: relative;
    padding: 10rem 0 4.5rem 0;
    background: var(--dark-overlay-gradient),
        url('https://images.pexels.com/photos/2219024/pexels-photo-2219024.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1') no-repeat center center;
    background-size: cover;
    background-attachment: fixed;
    /* Parallax effect for the main background */
    overflow: hidden;
    /* Crucial for containing the scrolling text */
}

.scrolling-text {
    position: absolute;
    top: 1.2rem;
    left: 70%;
    font-size: 6vw;
    font-weight: 800;
    color: rgba(255, 255, 255, 0.9);
    white-space: nowrap;
    will-change: transform;
    z-index: 1;
}

.process-section .container {
    position: relative;
    z-index: 2;
    /* Ensures content is on top of the scrolling text */
}

.section-header101 {
    margin-bottom: 4rem;
    max-width: 600px;

}

.section-header101 .heading101 {

    color: var(--white);
    font-size: var(--title-size);
    font-weight: 600;
    margin-bottom: 1rem;
    margin-top: 3rem;

}

.section-header101 .subheading101 {
    color: var(--white);

    font-size: 13px;
    opacity: 0.8;


}

.process-step101 {
    text-align: center;
    position: relative;
    padding: 1rem;
    background-color: color-mix(in srgb, var(--secondary-color) 70%, transparent);
    opacity: 0.8;
}

/* Dashed line connector */
.process-step101:not(:last-child)::after {
    content: '';
    position: absolute;
    top: 27px;
    /* Aligns with the middle of the number circle */
    left: 50%;
    width: 100%;
    height: 1px;
    background-image: linear-gradient(to right, var(--border-color) 50%, transparent 50%);
    background-size: 10px 1px;
    z-index: 1;
}

.step-number101 {
    width: 55px;
    height: 55px;
    margin: 0 auto 1.5rem auto;
    border: 2px solid var(--border-color);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 600;
    color: var(--white);
    background-color: var(--topbar-color);
    position: relative;
    z-index: 2;
    /* Sits on top of the dashed line */
    transition: border-color 0.3s ease;
}

.process-step101:hover .step-number101 {
    background-color: var(--hover-color2);

}

.step-title101 {
    color: var(--white);
    font-weight: 600;
    font-size: var(--heading-size);
    margin-bottom: 0.5rem;
}

.step-description101 {
    color: var(--white);
    opacity: 0.7;
    font-size: var(--para-size);
}

/* Animation for fade-in on scroll */
.fade-in {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.fade-in.is-visible {
    opacity: 1;
    transform: translateY(0);
}





/* faq section code******************************** */

.faq-container {

    background-color: var(--bg1-color);
}



.left-section {

    padding: 10px;

    min-height: 1px !important;


    transition: min-height 0.3s ease;
}


.faq-title {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--heading-color);
    margin-bottom: 10px;
    line-height: 1.2;
}

.faq-description {
    color: var(--para-color);
    font-size: var(--para-size);
    line-height: 1.5;
    margin-bottom: 10px;
}




.right-section {
    flex: 1;
    padding: 40px;
}

.faq-item {

    position: relative;
    margin-bottom: 10px;
    border-left: 8px solid var(--primary-color);
    box-shadow: 0 1px 0 rgba(0, 0, 0, .05);

}

.faq-item:last-child {
    border-bottom: none;
}

.faq-question {
    background: var(--bg1-color);
    /* background-color: transparent; */
    border: none;
    padding: 15px 40px 18px 10px;
    font-size: var(--heading-size);
    font-weight: 500;
    color: var(--header-color);
    cursor: pointer;
    width: 100%;
    text-align: left;
    position: relative;
    transition: all 0.3s ease;
    box-shadow: 5px 5px 27px rgba(0, 0, 0, 0.1);

}



.faq-question::after {
    content: '\f107';
    font-family: 'Font Awesome 6 Free';
    font-weight: 900;
    position: absolute;
    right: 3%;
    top: 50%;
    transform: translateY(-50%) rotate(-90deg);
    transition: transform 0.3s ease;
    font-size: 16px;
    color: var(--btn-color);
}

.faq-answer {
    max-height: 0;
    overflow: hidden;
    transition: 0.3s ease;
    padding: 0;
    color: var(--para-color);
    font-size: var(--para-size);
    line-height: 1.6;
    box-shadow: 5px 5px 27px rgba(0, 0, 0, 0.1);
}


/* Active states */
.faq-item.active .faq-question::after {
    transform: translateY(-50%) rotate(0deg);
}

.faq-item.active .faq-answer {
    max-height: 200px;
    padding: 5px 10px 5px 10px;

}



@media (max-width: 768px) {
    .faq-wrapper {
        flex-direction: column;
    }

  

    .right-section {
        padding: 10px;
    }

 
}




/* ***************************our partner section code****************************** */
.partners-section {
    background-color: var(--bg2-color);
}

.partner-heading {
    font-size: var(--title-size);
    color: var(--heading-color);
    font-weight: 600;
}

.partner-para {
    color: var(--para-color);
    font-size: var(--para-size);
}

/* 2. Swiper Container & Slide Styling */
.swiper {
    width: 100%;
    height: 100%;
}

.swiper-slide {
    text-align: center;
    font-size: 18px;
    background: transparent;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 1rem 0;
}


.swiper-slide img {
    display: block;
    width: 150px;
    height: auto;
    object-fit: contain;
    filter: grayscale(100%);
    opacity: 0.7;
    transition: filter 0.3s ease, opacity 0.3s ease;
}

.swiper-slide:hover img {
    filter: grayscale(0%);
    opacity: 1;
}

/* Optional: Style for the pagination dots */
.swiper-pagination-bullet-active {
    background-color: var(--secondary-color);
}

.swiper-horizontal>.swiper-pagination-bullets,
.swiper-pagination-bullets.swiper-pagination-horizontal {
    bottom: -6px;


}


/* ************************************AFT PRODUCTS SECTION CODE********************************* */
.aftproducts-section {
  background-color: var(--bg2-color);
}

.aftproducts-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-radius: var(--radius);
  background-color: var(--bg1-color);
}

.card-footer {
  background-color: var(--bg1-color);
}

.aftproducts-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.1) !important;
}

.aftproducts-img-ratio {
  position: relative;
  width: 100%;
  padding-top: 100%;
  overflow: hidden;
}

.aftproducts-img-ratio img {
  aspect-ratio: 1 / 1;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: auto;
  object-fit: cover;
}

.aftproducts-img-container {
  overflow: hidden;
}

.aftproducts-img-top {
  transition: transform 0.4s ease;
}

.aftproducts-card:hover .aftproducts-img-top {
  transform: scale(1.05);
}

.aftproducts-link {
  color: var(--btn-color2);
  font-size: var(--para-size);
}

.aftproducts-link svg {
  color: var(--primary-color);
}

.aftproducts-link:hover {
  color: var(--hover-color2);
}

.aftproducts-title {
  position: relative;
  display: inline-block;
  
  
  text-decoration: none;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-size: var(--heading-size);
  font-weight: 600;
  color: var(--heading-color);
  margin: 0 0 8px;
  display: block;
}

.hastag{
    font-size: var(--topbar-size);
    color: var(--primary-color);
    font-weight: 600;
    margin: 8px 0px;
}
.aftproducts-text {
  font-size: var(--para-size);
  color: var(--para-color);
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
min-height: calc(1.5em * 3);
}

.aftproducts-title-link {
  text-decoration: none;
}

.aftproducts-title:hover {
  color: var(--hover-color2);
}


/* *********************category page section code************************** */


 /* Section Container */
        .lab-section {
            background-color: var(--bg1-color);
        }
        
        /* Content Section Wrapper */
        .content-section {
            width: 100%;
        }
        
        /* Left Container - Image and Buttons Float Left */
        .left-content-wrapper {
            float: right;
            max-width: 400px;
            width: 100%;
            margin-right: 1.5rem;
            margin-bottom: 1rem;
        }
        
        /* Image Container - 1:1 Aspect Ratio */
        .image-container {
            aspect-ratio: 1/1;
            position: relative;
            width: 100%;
            padding-bottom: 100%; /* 1:1 Aspect Ratio */
            overflow: hidden;
            border-radius: 0;
            margin-bottom: 20px;
        }
        
        .image-container img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
      
        
        /* Text Content Styles */
        .product-description {
            
            font-size: var(--heading-size);
            color: var(--heading-color);
            line-height: 1.6;
            text-align: justify;
        }
        
        .product-description h1, .product-description h2,.product-description h3{
            font-size: var(--heading-size);
            font-weight: 600;
            color: var(--heading-color);
            /* margin-bottom: 16px; */
            line-height: 1.6;
        }
        
      
        
        .product-description p {
            font-size: var(--para-size);
            /* font-weight: 400; */
            color: var(--para-color);
            line-height: 1.6;
            text-align: justify;
            /* margin-bottom: 15px; */
        }
        
        /* Clear Float */
        .clearfix::after {
            content: "";
            display: table;
            clear: both;
        }
        



    /* ************** Table Styles ******************** */
        .table-section {
            padding: 0px 0px 56px 0px;
            background-color: var(--bg1-color);
        }

        .custom-table {
            width: 100%;
            border-collapse: collapse;
            background-color: var(--white);
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
            
            display: block;
            overflow-y: auto;
            overflow-x: auto;
            border-radius: var(--radius);
            min-width: 1200px;
            cursor: pointer;
        }
        /* Scroll wrapper for responsive */
.table-responsive {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}



        .custom-table thead {
            position: sticky;
            top: 0;
            background-color: var(--secondary-color);
            z-index: 10;
        }

        .custom-table thead tr {
            background-color: var(--secondary-color);
        }

        .custom-table thead td {
            color: var(--white);
            /* font-weight: 700; */
            font-size: var(--para-size);
            padding:8px 15px;
            text-align: left;
            border-bottom: 2px solid var(--primary-color);
        }

        .custom-table tbody tr {
            border-bottom: 1px solid var(--light-color);
            transition: background-color 0.2s ease;
        }

        .custom-table tbody tr:hover {
            background-color: var(--bg2-color);
            color: var(--white) !important;
        }

        .custom-table tbody tr:last-child {
            border-bottom: none;
        }

        .custom-table tbody td {
            padding: 4px;
            font-size: 12px;
            color: var(--para-color);
        }
     

        .custom-table tbody td:first-child {
            color: var(--white);
            font-weight: 500;
            background-color: var(--primary-color);
            font-size: 13px;
        }

        /* Scrollbar Styling */
        .custom-table::-webkit-scrollbar {
            width: 4px;
            height: 4px;
        }

        .custom-table::-webkit-scrollbar-track {
            background: var(--primary-color);
        }

        .custom-table::-webkit-scrollbar-thumb {
            background: var(--border-light);
            border-radius: 4px;
            
        }

        .custom-table::-webkit-scrollbar-thumb:hover {
            background: var(--secondary-color);
        }
/* Table Body */
.custom-table tbody td {
  padding: 6px 8px;
  font-size: 12px;
  color: var(--para-color);
  white-space: nowrap; /* prevents text from breaking */
}

.custom-table tbody td:first-child {
  color: var(--white);
  font-weight: 500;
  background-color: var(--primary-color);
  font-size: 13px;
}

/* Scrollbar Styling */
.table-responsive::-webkit-scrollbar {
  height: 6px;
}
.table-responsive::-webkit-scrollbar-track {
  background: var(--primary-color);
}
.table-responsive::-webkit-scrollbar-thumb {
  background: var(--border-light);
  border-radius: 4px;
}
.table-responsive::-webkit-scrollbar-thumb:hover {
  background: var(--secondary-color);
}

/* Mobile tweaks */
@media (max-width: 768px) {
  .custom-table {
    min-width: 800px; /* reduce scroll width on small screens */
  }
}




/* ******************************realted category section code****************************************** */

.section-14 {
   

    background: var(--bg2-color);
}

.card-14 {


    height: 100%;
    border-radius: var(--radius);

}

/* Aspect ratio wrapper */

.card-img-wrapper12 {
    height: 100%;
    width: auto;

    overflow: hidden;
}

.card-img-wrapper12 img {
    aspect-ratio: 1 / 1;
    width: 100%;
    height: 100%;
    object-fit: cover;
    background: var(--background2-color);
    transition: all 0.5s ease;
    border-radius: var(--radius);
      /* object-fit: contain;
    object-position: center; */
}

.heading-text {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--heading-color);
}

.heading-underline {
    height: 4px;
    width: 60px;
    border-radius: 2px;
    background: var(--secondary-color);
}

.catogery_link {
    color: var(--header-color);
}

.card-img-wrapper12 img:hover {
    transform: scale(1.05);
}



/* Typography */

.catrogery-heaading {
    color: var(--heading-color);
    font-size: var(--heading-size);
    font-weight: 600;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.desc-14 {
    color: var(--para-color);

    font-size: var(--para-size);

    line-height: 1.6;

    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
    margin-bottom: 5px;
}


/* ***************************SEO SECTION CODE****************** */
.section-highlight {
    background: var(--bg1-color);
}

.feature-copy {
    position: relative;
    color: var(--para-color);
    font-size: 14px;
    line-height: 1.6;
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
    background: var(--background2-color);
    padding: 18px 10px;
    overflow: hidden;
}

/* Collapse content initially */
.feature-copy .seo-content61 {
    max-height: 315px;
    /* collapsed */
    overflow: hidden;
    transition: max-height 0.5s ease;
}

.scrollcard {
    width: 100%;
}

.scrollcard img {
    aspect-ratio: 1/1;
}

.seo-content61 h2 {
    font-size: var(--heading-size);
    color: var(--heading-color);
    font-weight: 600;
}

.seo-content61 h3,
.seo-content61 h4,
.seo-content61 li,
.seo-content61 ul,
.seo-content61 p {
    font-size: var(--para-size);
    color: var(--para-color);
}

/* Hidden checkbox */
.read-more-toggle {
    display: none;
}

/* Expand when checked */
.read-more-toggle:checked~.seo-content61 {
    max-height: 2000vh;
    /* enough so text flows under image */
}

/* Read more button */
.read-more-btn {
    display: block;
    text-align: left;
    /* button floats right side */
    margin-top: 10px;
    color: var(--btn-color);
    font-size: var(--heading-size);
    cursor: pointer;
    transition: color 0.3s;
}

/* Button hover */
/* .read-more-btn:hover {
    color: var(--secondary-color);
} */

/* Toggle text dynamically */
.read-more-btn::after {
    content: "Show More...";
    color: var(--primary-color);
    font-size: var(--para-size);
}

.read-more-toggle:checked~.read-more-btn::after {
    content: "Show Less...";
    color: var(--secondary-color);
    font-size: var(--para-size);

}


/************************** about us page /*********************************** */
.section-11 {
    background: var(--bg2-color);
}

/* Image styles */
.section-11 .image-box {
    /* width: 100%; */
    height: 100%;
    /* display: block; */

}

.section-11 .image-box img {
    aspect-ratio: 1/1;
    width: 100%;
    height: auto;

}

/* Content text */
.section-11 .content-box {
    color: var(--boxtext-color);
    font-size: 1rem;
    line-height: 1.6;
}

.section-11 .content-box .abthead01 {
    color: var(--heading-color);
    font-size: var(--heading-size);
    font-weight: 600;
    margin-bottom: 10px;
}

.abtpara01 {
    /* font-size: var(--para-size); */
    /* color: var(--para-color); */
    line-height: 1.6;
    text-align: justify;
}
.abtpara01 h2 {
    font-size: var(--heading-size);
    color: var(--heading-color);
    font-weight: 600;
}


.abtpara01 h3 {
    font-size: var(--heading-size);
    color: var(--heading-color);
    font-weight: 600;
}

.abtpara01 h4 {
    font-size: var(--heading-size);
    color: var(--heading-color);
    font-weight: 600;
}

.abtpara01 p {
    font-size: var(--para-size);
    color: var(--para-color);
    font-weight: 600;
    line-height: 1.6;
}



/* ***************************SEO SECTION CODE****************** */
.section-about {
    background: var(--bg2-color);
}

.feature-about {
    position: relative;
    color: var(--para-color);
    font-size: 14px;
    line-height: 1.6;
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
    background: var(--background2-color);
    padding: 18px 10px;
    overflow: hidden;
}

/* Collapse content initially */
.feature-about .seo-contentabout61 {
    max-height: 315px;
    /* collapsed */
    overflow: hidden;
    transition: max-height 0.5s ease;
}

.scrollcardabout {
    width: 100%;
}

.scrollcardabout img {
    aspect-ratio: 1/1;
}

.seo-contentabout61 h2 {
    font-size: var(--heading-size);
    color: var(--heading-color);
    font-weight: 600;
}

.seo-contentabout61 h3,
.seo-contentabout61 h4,
.seo-contentabout61 li,
.seo-contentabout61 ul,
.seo-contentabout61 p {
    font-size: var(--para-size);
    color: var(--para-color);
}

/* Hidden checkbox */
.read-more-toggle {
    display: none;
}

/* Expand when checked */
.read-more-toggle:checked~.seo-contentabout61 {
    max-height: 2000vh;
    /* enough so text flows under image */
}

/* Read more button */
.read-more-btn {
    display: block;
    text-align: left;
    /* button floats right side */
    margin-top: 10px;
    color: var(--btn-color);
    font-size: var(--heading-size);
    cursor: pointer;
    transition: color 0.3s;
}

/* Button hover */
/* .read-more-btn:hover {
    color: var(--secondary-color);
} */

/* Toggle text dynamically */
.read-more-btn::after {
    content: "Show More...";
    color: var(--primary-color);
    font-size: var(--para-size);
}

.read-more-toggle:checked~.read-more-btn::after {
    content: "Show Less...";
    color: var(--secondary-color);
    font-size: var(--para-size);

}





/* ****************************blog page code**************************** */

.blog-section05 {
    background: var(--bg2-color);
}

/* 1. Section Header Styling */
.section-header05 .section-title05 {
    font-size: 2.5rem;
    font-weight: 700;
    /* A deep, professional blue for the main title */
    color: #1A2B48;
    margin-bottom: 0.5rem;
}

.section-header .section-subtitle {
    font-size: 1.1rem;
    color: #6c757d;
    /* Muted text color for the subtitle */
}

/* 2. Blog Card Styling */
.blog-card05 {
    border: none;
    border-radius: var(--radius);
    box-shadow: 0 4px 25px rgba(0, 0, 0, 0.08);
    overflow: hidden;
    /* Ensures the image corners are rounded */
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    height: 100%;
    /* Makes cards in the same row equal height */
}

.blog-card05:hover {
    transform: translateY(-5px);
    /* Subtle lift effect on hover */
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.blog-card05 .card-img-container05 {
    position: relative;
    /* Anchor for the date badge */
}

.blog-card05 .card-img-top05 {
    aspect-ratio: 16 / 10;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* 3. Date Badge Overlay */
.date-badge05 {
    position: absolute;
    top: 1rem;
    /* 16px from top */
    right: 1rem;
    /* 16px from right */
    background-color: var(--primary-color);
    color: var(--white);
    border-radius: var(--radius);
    padding: 0.5rem 0.75rem;
    text-align: center;
    line-height: 1.1;
    font-weight: 600;
}

.date-badge05 .day05 {
    display: block;
    font-size: var(--heading-size);
}

.date-badge05 .month05 {
    display: block;
    font-size: var(--para-size);
    text-transform: uppercase;
}

/* 4. Card Body Content Styling */
.blog-card05 .card-title05 {
    font-size: 1.2rem;
    font-weight: 700;
    margin-bottom: 0.75rem;

}

.blog-card05 .card-title05 a {
    text-decoration: none;
    color: var(--heading-color);
    font-size: var(--heading-size);
    font-weight: 600;
    display: -webkit-box;
    -webkit-line-clamp: 1;
    -webkit-box-orient: vertical;
    overflow: hidden;

    transition: color 0.3s ease;
}

.blog-card05 .card-title05 a:hover {
    color: var(--hover-color2)

}

.blog-card05 .card-text05 {
    color: var(--para-color);
    font-size: var(--para-size);
    line-height: 1.6;
    margin-bottom: 10px;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;

}


/* **************************** NEW FAQ SECTION CODE************************************  */


.faq-section62{
            background-color: var(--bg1-color);
            padding: 6px 0px 56px 0px;
        }
        
        /* --- Bootstrap Nav Tabs Styling --- */
        .faq-nav-tabs {
            border-bottom: none;
            justify-content: center;
        }
        .nav-link{
            margin-bottom: 5px;
        }
        .faq-nav-tabs .nav-link {
            border: none;
            color: var(--white);
            background-color: var(--primary-color);
            border-radius: var(--radius);
            padding: 0.5rem 1.5rem;
            font-weight: 500;
            margin: 0.5rem;
            transition: all 0.2s ease-in-out;
        }
        .faq-nav-tabs .nav-link:hover{
            background: var(--hover-color1);
        }
        .faq-nav-tabs .nav-link.active {
            color: var(--white);
            background-color: var(--hover-color1);
        }
        
        /* --- Custom Accordion Styles --- */
        .custom-accordion-item {
            /* background-color: var(--bg2-color); */
            
            border-radius: 0.75rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
            margin-bottom: 1rem;
            padding: 1.25rem 1.5rem;
        }
        .custom-accordion-question {
            font-weight: 500;
            color: var(--heading-color);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .custom-accordion-answer {
            max-height: 0;
            overflow: hidden;
            color: var(--para-color);
            transition: max-height 0.3s ease-in-out, padding-top 0.3s ease-in-out;
        }
        
        /* Active State (Toggled by JavaScript) */
        .custom-accordion-item.active .custom-accordion-question {
            font-weight: 600;
            color: var(--secondary-color);
        }
        .custom-accordion-item.active .custom-accordion-answer {
            max-height: 200px;
            padding-top: 0.75rem;
            font-size: var(--para-size);

        }
        
        /* Plus/Minus Icon */
        .icon-toggle {
           width: 1.75rem;
    height: 1.75rem;
    background-color:var(--primary-color);  
    color: var(--white);           
    font-weight: bold;
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: var(--radius); 
    cursor: pointer;
        }
        .custom-accordion-item.active .icon-toggle {
              background-color: var(--hover-color1); 
    background-image: none; 
              }

              .custom-accordion-item.active .icon-toggle::after {
    content: "−";  /* minus sign */
}

/* Default state: show plus */
.icon-toggle::after {
    content: "+";  /* plus sign */
}


/* ************************BLOG DETIL PAGE SECTION************************************ */
.blog-section105{
    background-color: var(--bg2-color);
}

.main-content105 {
            background-color: var(--bg1-color);
            padding: 2rem;
            border: 1px solid var(--border-color);
        }
        
        @media (max-width: 767.98px) {
            .main-content105 {
                padding: 1.5rem;
            }
        }

        .blog-title-wrapper105 {
            display: flex;
            align-items: flex-start;
            gap: 0.75rem;
            margin-bottom: 10px;
        }
        
        .blog-title-wrapper105 .title-icon105 {
            flex-shrink: 0;
            width: 24px;
            height: 24px;
            margin-top: 0.5rem;
        }

        .blog-title105 {
            font-size: 2.25rem;
            font-weight: 900;
            color: var(--heading-color);
            line-height: 1.3;
        }

        .blog-image105 {
            width: 100%;
            aspect-ratio: 16 / 9;
            object-fit: cover;
            border-radius:var(--radius) ;
            margin-bottom: 2rem;
        }
       .post-dateX {
    font-size: var(--para-size);
    color: var(--para-color);
    font-weight: 600;
}
        
        .blog-body105 h2, .blog-body105 h3, .blog-body105 h4 {
            font-size: var(--heading-size);
            font-weight: 600;
            
            color: var(--heading-color);
            margin-top: 1rem;
        }

            /* --- NEW/MODIFIED STYLE FOR THE DATE --- */
        .blog-meta105 {
            /* margin-top: 1rem;
            margin-bottom: 1rem; */
            color: var(--primary-color);
            font-size: var(--para-size);
            display: flex;
            font-weight: 700;
            align-items: center;
            gap: 0.5rem;
        }
        
        .blog-meta105 .meta-icon {
            width: 16px;
            height: 16px;
        }
        

        .blog-body105 p {
            color: var(--para-color);
            line-height: 1.6;
            font-size: var(--para-size);
        }

        .blog-body105 strong {
            color: var(--heading-color);
            font-weight: 700;
        }

        /* --- Sidebar --- */
        .sidebar105 .widget105 {
            background-color: var(--white);
            padding: 1.5rem;
            border: 1px solid var(--border-color);
        }
        
        .widget-title105 {
            font-size: var(--heading-size);
            font-weight: 600;
            color: var(--heading-color);
            padding-bottom: 0.75rem;
           margin-bottom: 10px;
            border-bottom: 1px solid var(--primary-color);
        }

        .related-blogs-list105 {
            list-style: none;
            padding: 0;
            margin: 0;
        }
        
        .related-post-item105 {
            display: flex;
            gap: 1rem;
        }
        
        .related-post-item105:not(:last-child) {
            margin-bottom: 1rem;
        }

        .related-post-item105 img {
            aspect-ratio: 4 / 3;
    width: 100%;
    height: auto;
            border-radius: var(--radius)
        }

        .related-post-item105 .post-title105 {
            font-weight: 700;
            line-height: 1.6;
            font-size: var(--para-size);
            
        }

        .related-post-item105 .post-title105 a {
            text-decoration: none;
            color: var(--heading-color);
            transition: color 0.3s ease;
        }
        
        .related-post-item105 .post-title105 a:hover {
            color: var(--hover-color2);
        }
        
        .related-post-item105 .post-excerpt105 {
            font-size: 14px;
            color: var(--para-color);
            line-height: 1.5;
             display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
        }
        


        /* *************************project section code******************** */
        
      .project-gallery-section {
            background-color: var(--bg1-color);
        }

        .section-header h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .project-card {
            display: block;
            text-decoration: none;
            border-radius: var(--radius);
            padding: 0.2rem;
            background-color: var(--border-light);
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
            position: relative;
            overflow: hidden;
            height: 100%;
        }

        .project-card img {
            width: 100%;
            height: auto;
            aspect-ratio: 1/1;
            object-fit: cover;
        }

        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        }

        .card-hover-title {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(to top, rgb(211 66 11), #00000099);
            color: var(--white);
            padding: 2rem 1rem 1rem 1rem;
            text-align: center;
            opacity: 0;
            transform: translateY(100%);
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        .card-hover-title .galleryhead {
            margin: 0;
            font-size: var(--heading-size);
            color: var(--white);
            font-weight: 600;
        }
        
        /* Show the title on hover */
        .project-card:hover .card-hover-title {
            opacity: 1;
            transform: translateY(0);
        }

/* ****************************DESIGN AND TESTING SECTION******************************* */


/* *********************************image_top_section****************************** */
 .designs-section-110 {
            
            background-color: var(--bg1-color);
        }

        .section-header-110 .heading-110 {
            font-weight: 700;
            font-size :var(--title-size);
            color: var(--primary-color);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .section-header-110 .subheading-110 {
            max-width: 600px;
            color: var(--para-color);
            font-size: var(--para-size);
            line-height: 1.6;
        }

        .design-card-110 {
            /* background-color: var(--white); */
            /* border: 1px solid var(--secondary-color); */
            border-radius: var(--radius);
            padding: 2rem;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            height: 100%; /* Ensures all cards in a row have the same height */
        }

        .design-card-110:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.1);
        }

        .design-card-110 .card-image-110 {
            aspect-ratio: 2/1;
            width: 100%;

            height: auto;
            object-fit: contain;
            margin-bottom: 1rem;
        }

        .design-card-110 .card-title-110 {
            font-size: var(--heading-size);
            font-weight: 600;
            color: var(--heading-color);
            margin-bottom: 0.5rem;
        }
        
        .design-card-110 .card-text-110 {
            font-size: var(--para-size);
            color: var(--para-color);
            line-height: 1.6;
        }

        /* ************video and text section code************************ */

          .video-section {
            background: var(--bg2-color);
        }
       

        .video-container {
            position: relative;
            width: 100%;
            /* Maintain 16:9 aspect ratio for responsive video */
            padding-bottom: 56.25%; 
            height: 0;
            overflow: hidden;
            border-radius:var(--radius);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }

        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 0;
            border-radius: var(--radius)
        }

        .video-description-section h2, .video-description-section h3, .video-description-section h4 {
            font-size: var(--heading-size);
            font-weight: 600;
            color: var(--heading-color);
            line-height: 1.6;
        }
        .video-description-section p {
            font-size: var(--para-size);
            color: var(--para-color);
            line-height: 1.6;
            text-align: justify;
        }
        
        @media (max-width: 991.98px) {
            .video-description {
                margin-top: 2rem;
            }
        }

/* *****************************content section code value****************************** */

             .content-section {
            background: var(--bg1-color);
        }



       
        .section-intro {
            font-size: var(--para-size);
            line-height: 1.6;
            color: var(--para-color);
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }

        .supplier-card {
            background-color: var(--bg2-color);
            border: 1px solid var(--border-color);
            border-left: 4px solid var(--primary-color);
            padding: 2rem;
            border-radius: 0.5rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
        }
        .design-header span{
                 display: inline-block;
            background-color: var(--primary-color);
            color: var(--white);
            padding: 0.5rem 1.25rem;
            border-radius: 50rem;
            font-size: 0.8rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 1.5rem;
        }
        .headidesgin{
            font-weight: 700;
            font-size: var(--heading2-size);
            color: var(--heading-color);
            margin-bottom: 1.5rem;
        }


        .supplier-card h2 {
            font-size: var(--heading-size);
            color: var(--heading-color);
            font-weight: 600;
            margin-bottom: 1rem;
        }
        
        .supplier-detail {
            display: flex;
            align-items: flex-start;
            gap: 1rem;
            font-size: var(--para-size);
            color: var(--para-color);
        }
        
        .supplier-detail:not(:last-child) {
            margin-bottom: 1rem;
        }

        .supplier-detail svg {
            /* font-size: 1.25rem; */
            margin-top: 0.2rem;
            color: var(--primary-color);
        }
        
        .supplier-detail strong {
            color: var(--heading-color);
        }
        
        .supplier-detail ul {
            padding-left: 1.25rem;
            margin-bottom: 0;
        }
        .desginpara{
            font-size: var(--para-size);
            color: var(--para-color);
            line-height: 1.6;
            text-align: justify;
        }

/* *******************contact us section code**************************** */
        .contact-section-115 {
            background: var(--bg1-color);
        }

        .contact-content-115 .heading-115 {
            font-size: var(--title-size);
            font-weight: 600;
            color: var(--heading-color);
            line-height: 1.6;
            margin-bottom: 1rem;
        }

        .contact-content-115 .description-115 {
            color: var(--para-color);
            font-size: var(--para-size);
            margin-bottom: 2rem;
            line-height: 1.8;
        }
        
        .contact-card-115 {
            
            border: 1px solid var(--primary-color);
            padding: 2rem;
            border-radius: var(--radius);
            height: 100%;
        }
        
        .contact-card-115 svg {
            
            color: var(--primary-color);
            margin-bottom: 1rem;
        }
        
        .contact-card-115 .card-title-115 {
            font-size: var(--heading-size);
            font-weight: 600;
            color: var(--heading-color);
            margin-bottom: 1rem;
        }

        .contact-card-115 .card-text-115 {
            color: var(--primary-color);
            line-height: 1.8;
            font-size: var(--para-size)
        }

        /* --- Form Wrapper --- */
        .form-wrapper-115 {
            background-color: var(--primary-color);
            padding: 2.5rem;
            border-radius: var(--radius);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.08);
        }

        .form-wrapper-115 .form-title-115 {
            font-size: var(--heading2-size);
            font-weight: 600;
            color: var(--white);
            margin-bottom: 2rem;
        }
        
        .form-control-115 {
            /* background-color: var(--secondary-color); */
            /* border: 1px solid var(--secondary-color); */
            padding: 0.85rem 1.1rem;
            transition: border-color 0.3s ease;
        }
        
        .form-control:focus {
            background-color: var(--bg2-color);
            border-color: var(--secondary-color);
            box-shadow: none;
        }
        
        .btn-submit-115 {
            background-color: var(--secondary-color);
            color: var(--white);
            border: none;
            padding: 0.85rem 2rem;
            font-weight: 500;
            border-radius: var(--radius);
            transition: background-color 0.3s ease;
        }
        
        .btn-submit-115:hover {
            background-color: var(--bg2-color);
             color: var(--hover-color2);
        }
        
        @media (max-width: 991.98px) {
            .form-wrapper-115 {
                margin-top: 3rem;
            }
        }
        
        /* --- Map Section --- */
        .map-section-115 iframe {
            width: 100%;
            height: 450px;
            border: 0;
            display: block; /* Removes tiny space below iframe */
        }



        /*************************** privacy policy content********************** */

.privacy-container {


    background-color: var(--bg2-color);
}

.heading-1 {
    

    font-size: var(--heading2-size);

    color: var(--heading-color);

    margin-bottom: 20px;

    font-weight: 600;
}

.privacy-container h1,.privacy-container h2,.privacy-container h3,.privacy-container h4
 {
    font-size: var(--heading-size);
    font-weight: 600;
    color: var(--heading-color);
}

.privacy-container p, .privacy-container li, .privacy-container ul{
    font-size: var(--para-size);

    color: var(--para-color);
}

.privacy-container a {
    font-size: var(--para-size);

    color: var(--primary-color);
}
.privacy-box{
    padding: 20px;
    background: var(--bg1-color);
}



/* *****************************siteMap Section code**************************** */

/* ============================
   Sitemap Section Styling
============================ */
.sitemap-section {
    
    background: var(--bg2-color);

}
.sitemapbox{
    padding: 20px;
    background: var(--bg1-color);
}
.sitemap-section .sitempheading {
    font-size: var(--heading2-size);
    font-weight: 600;
    margin-bottom: 20px;
    border-bottom: 3px solid var(--secondary-color);
    display: inline-block;
    padding-bottom: 5px;
    color: var(--header-color);
}

/* Root UL */
.sitemapcon {
    list-style: none;
    padding-left: 0;
    margin: 0;
    font-size: var(--para-size);
}

/* Parent LI */
.sitemapcon>li {
    position: relative;
    margin: 10px 0;
    padding-left: 20px;
}

/* Add vertical line before items */
.sitemapcon>li::before {
    content: "";
    position: absolute;
    top: 0;
    left: 8px;
    bottom: 0;
    border-left: 2px solid var(--primary-color);
}

/* Horizontal line for each item */
.sitemapcon>li::after {
    content: "";
    position: absolute;
    top: 12px;
    left: 8px;
    width: 10px;
    border-top: 2px solid var(--primary-color);
}

/* Links */
.sitemapcon a {
    text-decoration: none;
    color: var(--para-color);
    font-size: var(--para-size);
    transition: color 0.2s;
}

.sitemapcon a:hover {
    color: var(--hover-color2);
}

/* Subcategories */
.sitemapsubcat {
    list-style: none;
    margin: 5px 0 5px 20px;
    padding-left: 15px;
    border-left: 2px solid var(--secondary-color);
}

.sitemapsubcat li {
    position: relative;
    margin: 10px 0;
    padding-left: 15px;
}

.sitemapsubcat li::before {
    content: "";
    position: absolute;
    top: 12px;
    left: -15px;
    width: 15px;
    border-top: 2px solid var(--secondary-color);
}

/* Responsive adjustments */
@media (max-width: 767px) {
    .sitemap-section {
        padding: 20px 10px;
    }

    .sitemap-section .you_may {
        font-size: 16px;
    }

    .sitemapcon {
        font-size: 13px;
    }
}


/* ********************market area section code ******************** */


/* Section Wrapper */
.market-area {
    background: var(--bg2-color)
}

/* Heading */
.Marektheading {
    text-align: center;
    margin-bottom: 30px;
}

.Marektheading {
    font-size: var(--title-size);
    font-weight: 600;
    color: var(--heading-color);
}



/* Sub-headings (States & Cities titles) */
.market-area h2 {
    font-size: var(--heading2-size);
    font-weight: 600;
    margin: 30px 0 15px;
    color: var(--heading-color);
    border-left: 5px solid var(--primary-color);
    padding-left: 10px;
}

/* Market Cards */
.marketcard {
    display: block;
    text-align: center;
    padding: 12px 10px;
    
    border-radius: var(--radius);
    background: var(--bg1-color);
    box-shadow: 0 4px 10px rgba(59, 59, 59, 0.1);

    font-size: 16px;
    /* font-weight: 500; */
    color: var(--secondary-color);
    text-decoration: none;
    transition: all 0.3s ease;
}

/* Hover effect */
.marketcard:hover {
    /* background: var(--); */
    color: var(--hover-color2);

    transform: translateY(-3px);
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}


