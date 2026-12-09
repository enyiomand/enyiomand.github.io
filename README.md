---
layout: default
title: Data Analytics Portfolio
permalink: /
---

<!-- Professional Introduction -->

<div class="hero" id="home">

    <div class="hero-content">

        <span class="eyebrow">
            DATA ANALYST | BUSINESS INTELLIGENCE
        </span>

        <h1>Turning data into meaningful business insights.</h1>

        <p class="hero-description">
            Data Analyst with two years of experience in SQL, Excel
            and Power BI, with an interest in healthcare analytics,
            operational performance and data-driven decision-making.
        </p>

        <p class="hero-description">
            Data Analyst with two years of experience in SQL, Excel
            and Power BI, with an interest in healthcare analytics,
            operational performance and data-driven decision-making.
        </p>

        <div class="hero-actions">

            <a href="#projects" class="btn btn-primary">
                Explore Projects
            </a>

            {% if site.cv_url and site.cv_url != "" %}
            <a href="{{ site.cv_url | relative_url }}"
               class="btn btn-outline" download>
                Download CV
            </a>
            {% endif %}

        </div>

    </div>

    <div class="hero-visual">
        {% if site.logo %}
        <img src="{{ site.logo | relative_url }}"
             alt="Data analytics portfolio">
        {% endif %}
    </div>

</div>

<!-- Core Technical Skills -->

<div class="core-skills">

    <span class="skill-tag">SQL Server</span>
    <span class="skill-tag">Power BI</span>
    <span class="skill-tag">Microsoft Excel</span>
    <span class="skill-tag">SSIS / ETL</span>
    <span class="skill-tag">DAX</span>
    <span class="skill-tag">Power Query</span>

</div>

<!-- Featured Projects -->

<section class="portfolio-section" id="projects">

    <div class="section-heading">

        <span class="eyebrow">PORTFOLIO</span>

        <h2>Featured Projects</h2>

        <p>
            Selected projects demonstrating my skills in data analysis,
            business intelligence, data modelling and operational
            performance analysis.
        </p>

    </div>

    <div class="project-grid">

        {% assign sorted_projects = site.projects | sort: "order" %}

        {% for project in sorted_projects %}

        <article class="project-card{% unless project.image %} project-card-compact{% endunless %}">

            <a href="{{ project.url | relative_url }}"
               class="project-image-link">

                {% if project.image %}

                <img class="project-image"
                     src="{{ project.image | relative_url }}"
                     alt="{{ project.title }}"
                     loading="lazy">

                {% else %}

                <div class="project-placeholder">
                    <span>SQL</span>
                    <small>Data Analysis</small>
                </div>

                {% endif %}

            </a>

            <div class="project-card-content">

                {% if project.category %}
                <span class="project-category">
                    {{ project.category }}
                </span>
                {% endif %}

                <h3>
                    <a href="{{ project.url | relative_url }}">
                        {{ project.title }}
                    </a>
                </h3>

                <p class="project-tools">
                    {{ project.tools }}
                </p>

                {% if project.period %}
                <p class="project-period">
                    {{ project.period }}
                </p>
                {% endif %}

                <p class="project-summary">

                    {% if project.summary %}

                        {{ project.summary }}

                    {% else %}

                        {{ project.content | markdownify | strip_html | strip | truncatewords: 35 }}

                    {% endif %}

                </p>

                <div class="project-actions">

                    <a href="{{ project.url | relative_url }}"
                       class="project-link">
                        Explore Project &rarr;
                    </a>

                    {% if project.github_url and project.github_url != "" %}

                    <a href="{{ project.github_url }}"
                       class="repository-link"
                       target="_blank"
                       rel="noopener noreferrer">
                        GitHub
                    </a>

                    {% endif %}

                </div>

            </div>

        </article>

        {% endfor %}

    </div>

</section>

<!-- Technical Expertise -->

<section class="portfolio-section" id="skills">

    <div class="section-heading">

        <span class="eyebrow">CAPABILITIES</span>

        <h2>Technical Expertise</h2>

        <p>
            Technical and analytical skills used to transform raw
            data into actionable business information.
        </p>

    </div>

    <div class="expertise-grid">

        <div class="expertise-card">
            <h3>Data Analysis</h3>
            <p>SQL, Microsoft Excel, DAX, exploratory data analysis
               and performance measurement.</p>
        </div>

        <div class="expertise-card">
            <h3>Business Intelligence</h3>
            <p>Power BI, interactive dashboards, KPI development
               and business performance reporting.</p>
        </div>

        <div class="expertise-card">
            <h3>Data Preparation</h3>
            <p>Power Query, SSIS, ETL processes, data cleaning,
               transformation and validation.</p>
        </div>

        <div class="expertise-card">
            <h3>Database Management</h3>
            <p>SQL Server, relational database design, SQL views
               and data integrity.</p>
        </div>

        <div class="expertise-card">
            <h3>Data Modelling</h3>
            <p>Dimensional modelling, fact and dimension tables,
               relationships and analytical data models.</p>
        </div>

        <div class="expertise-card">
            <h3>Business Analytics</h3>
            <p>Operational efficiency, resource utilisation,
               business problem-solving and decision support.</p>
        </div>

    </div>

</section>

<!-- Education -->

<section class="portfolio-section" id="education">

    <div class="section-heading">

        <span class="eyebrow">ACADEMIC BACKGROUND</span>

        <h2>Education</h2>

    </div>

    <div class="education-grid">

        <div class="education-card">

            <span class="qualification">MASTER'S DEGREE</span>

            <h3>MSc Artificial Intelligence and Data Science</h3>

            <p>University of Hull, United Kingdom</p>

            <span class="education-period">2024 – 2025</span>

        </div>

        <div class="education-card">

            <span class="qualification">BACHELOR'S DEGREE</span>

            <h3>BTech Mathematics and Computer Science</h3>

            <p>Federal University of Technology, Owerri, Nigeria</p>

        </div>

    </div>

</section>

<!-- Professional Contact -->

<section class="portfolio-section contact-section" id="contact">

    <div class="section-heading">

        <span class="eyebrow">GET IN TOUCH</span>

        <h2>Contact</h2>

        <p>
            I welcome opportunities to discuss data analytics,
            business intelligence and healthcare analytics projects.
        </p>

    </div>

    <div class="contact-links">

        {% if site.github_url and site.github_url != "" %}

        <a href="{{ site.github_url }}"
           class="btn btn-outline"
           target="_blank"
           rel="noopener noreferrer">
            GitHub
        </a>

        {% endif %}

        {% if site.linkedin_url and site.linkedin_url != "" %}

        <a href="{{ site.linkedin_url }}"
           class="btn btn-outline"
           target="_blank"
           rel="noopener noreferrer">
            LinkedIn
        </a>

        {% endif %}

        {% if site.email and site.email != "" %}

        <a href="mailto:{{ site.email }}"
           class="btn btn-outline">
            Email Me
        </a>

        {% endif %}

        {% if site.cv_url and site.cv_url != "" %}

        <a href="{{ site.cv_url | relative_url }}"
           class="btn btn-primary"
           download>
            Download CV
        </a>

        {% endif %}

    </div>

</section>
