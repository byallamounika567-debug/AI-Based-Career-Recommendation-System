# AI-Based-Career-Recommendation-System
import streamlit as st

st.set_page_config(
    page_title="AI Career Recommendation",
    page_icon="🎓"
)

st.title("🎓 AI-Based Career Recommendation System")

st.write(
    "Discover suitable career paths based on "
    "your interests and skills."
)

# Career skills database
careers = {
    "Software Developer": [
        "Python", "Java", "C++", "Problem Solving"
    ],

    "Data Scientist": [
        "Python", "Machine Learning", "Statistics",
        "Data Analysis"
    ],

    "Web Developer": [
        "HTML", "CSS", "JavaScript", "React"
    ],

    "Cybersecurity Analyst": [
        "Networking", "Linux", "Security",
        "Problem Solving"
    ],

    "AI Engineer": [
        "Python", "Machine Learning",
        "Deep Learning", "Mathematics"
    ],

    "Database Administrator": [
        "SQL", "Database", "Python",
        "Data Management"
    ]
}

# Student details
name = st.text_input("Enter Your Name")

st.subheader("Select Your Skills")

all_skills = [
    "Python", "Java", "C++", "Problem Solving",
    "Machine Learning", "Statistics",
    "Data Analysis", "HTML", "CSS",
    "JavaScript", "React", "Networking",
    "Linux", "Security", "Deep Learning",
    "Mathematics", "SQL", "Database",
    "Data Management"
]

selected_skills = st.multiselect(
    "Choose the skills you know:",
    all_skills
)

st.subheader("Select Your Interests")

interests = [
    "Programming",
    "Data Analysis",
    "Website Development",
    "Cybersecurity",
    "Artificial Intelligence",
    "Database Management"
]

selected_interests = st.multiselect(
    "Choose your interests:",
    interests
)

# Career recommendations
if st.button("Recommend My Career"):

    if not name or not selected_skills or not selected_interests:

        st.warning("Please fill in all the details.")

    else:

        scores = {}

        for career, skills in careers.items():

            matching = [
                skill for skill in skills
                if skill in selected_skills
            ]

            scores[career] = len(matching)

        # Sort careers by matching skills
        ranked_careers = sorted(
            scores.items(),
            key=lambda x: x[1],
            reverse=True
        )

        st.success(
            f"Hello {name}! Your career recommendations:"
        )

        for career, score in ranked_careers:

            if score > 0:

                percentage = (
                    score / len(careers[career])
                ) * 100

                st.subheader(career)

                st.write(
                    f"Skill Match: {percentage:.2f}%"
                )

                st.progress(int(percentage))

                missing = [
                    skill for skill in careers[career]
                    if skill not in selected_skills
                ]

                if missing:

                    st.write("Skills to improve:")

                    st.write(", ".join(missing))

                else:

                    st.write(
                        "You have all the listed skills!"
                    )

        if all(score == 0 for score in scores.values()):

            st.info(
                "No matching skills found. "
                "Try selecting more relevant skills."
            )