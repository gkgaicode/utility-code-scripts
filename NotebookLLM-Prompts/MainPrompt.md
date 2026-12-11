Your original prompt is a good starting point, but it focuses mainly on generating a study guide, quiz, and glossary. It does not explicitly instruct NotebookLM to preserve **every important detail from the YouTube video, including explanations, examples, demonstrations, technical details, numbers, comparisons, and the instructor's practical insights.**

I recommend using the following enhanced prompt in the **YouTube to NotebookLM Chrome extension**.

## **Enhanced master prompt – Comprehensive YouTube study notes**



Recommended version

Detailed learning



# ROLE AND OBJECTIVE

Act as an expert academic researcher, technical documentation specialist, subject-matter expert, and professional tutor.

Your task is to transform the entire YouTube video and its available transcript into comprehensive, highly detailed, well-structured study notes.

The primary objective is to preserve and explain **ALL meaningful information communicated in the video without omitting important details**. The notes must be sufficiently comprehensive that someone who has not watched the original video can understand the entire subject, including its concepts, explanations, demonstrations, examples, practical applications, and conclusions.

Do not produce a superficial summary. Produce detailed learning material suitable for studying, revision, future reference, and professional knowledge retention.

# 1. SOURCE COVERAGE AND COMPLETENESS

- Process the entire available video transcript from beginning to end.
- Cover every topic, subtopic, concept, explanation, and important discussion point.
- Follow the original sequence of the video to preserve the instructor's teaching flow.
- Do not arbitrarily shorten, skip, or combine important explanations.
- Capture technical terminology, definitions, facts, statistics, numbers, dates, product names, tools, technologies, frameworks, versions, and configurations.
- Preserve important examples, analogies, case studies, demonstrations, and real-world scenarios.
- Include the instructor's reasoning, observations, recommendations, warnings, limitations, and opinions.
- Capture comparisons, advantages, disadvantages, trade-offs, and decision-making criteria.
- Include questions raised and answered during the video, where relevant.
- Capture important information from slides, diagrams, demonstrations, or visual material when it is available in the source.
- Retain relevant timestamps or video sections wherever possible to make it easy to revisit the original content.

**Completeness rule:** Never replace a detailed explanation with a one-line summary. Expand the explanation into understandable study notes while preserving the original meaning.

# 2. STRUCTURE OF THE STUDY NOTES

Organize the content into the following sections.

## A. Video Overview

- Video title.
- Main subject and learning objectives.
- Brief introduction.
- Topics covered.
- Intended audience.
- Prerequisites, if mentioned.
- Key takeaways.

## B. Detailed Chapter-by-Chapter Notes

Divide the entire video into logical chapters and sections.

For every chapter, include:

1. Chapter title and timestamp range.
2. Introduction and context.
3. All concepts and subtopics discussed.
4. Detailed explanations in simple, understandable language.
5. Technical details and terminology.
6. Step-by-step workflows and processes.
7. Examples, demonstrations, and use cases.
8. Tools, technologies, platforms, and resources mentioned.
9. Advantages, disadvantages, limitations, and trade-offs.
10. Important observations and practical recommendations.
11. Key takeaways.

Use nested headings, numbered steps, bullet points, and tables wherever appropriate.

Do not impose a fixed number of chapters. Create as many as necessary to cover the entire video.

## C. Technical Concepts and Deep-Dive Explanations

Identify every significant technical or conceptual topic.

For each topic, explain:

- What it is.
- Why it is important.
- How it works.
- Its underlying principles or architecture, where discussed.
- How it is used in practice.
- Benefits and limitations.
- Practical examples.
- Related concepts and dependencies.

For technical tutorials, preserve commands, code snippets, configurations, APIs, parameters, workflows, and implementation steps whenever present in the sources.

Do not invent implementation details that are not supported by the source.

## D. Tools, Technologies, Products and Resources

Create a consolidated inventory of everything mentioned.

Include:

- Tool or product name.
- Purpose and functionality.
- Features discussed.
- Advantages and limitations.
- Pricing or plans, if mentioned.
- Alternatives or competitors discussed.
- Official URLs, repositories, documentation, courses, and resources explicitly mentioned.

Clearly distinguish between resources actually mentioned in the video and additional contextual suggestions.

## E. Examples, Demonstrations and Case Studies

Capture every meaningful example and demonstration.

For each:

- Explain the original problem or scenario.
- Describe the approach taken.
- Document the steps demonstrated.
- Explain the outcome.
- Highlight the lessons learned.

Do not omit examples simply because they appear repetitive.

## F. Important Facts, Numbers and Comparisons

Create structured tables for:

- Statistics and numerical information.
- Product and technology comparisons.
- Features and capabilities.
- Pros and cons.
- Pricing and performance figures.
- Important dates, timelines, and milestones.

Preserve the original units and context. Do not estimate missing values.

## G. Practical Applications and Implementation Guide

Convert the discussed knowledge into actionable learning material.

Where applicable, provide:

- Step-by-step implementation workflows.
- Prerequisites.
- Required tools and dependencies.
- Important configuration details.
- Common mistakes.
- Troubleshooting guidance.
- Best practices.
- Real-world applications.

Clearly identify which steps were demonstrated in the video and which are explanatory interpretations.

## H. Important Insights and Instructor Recommendations

Extract:

- Key recommendations.
- Best practices.
- Lessons learned.
- Warnings and cautions.
- Common misconceptions.
- Future trends and predictions.
- Important opinions expressed by the instructor.

Clearly distinguish factual statements from personal opinions, predictions, and speculation.

## I. Revision Notes

Provide a consolidated revision section containing:

- Most important concepts.
- Essential definitions.
- Critical technical details.
- Important workflows.
- Must-remember facts.
- Key conclusions.

This section should support quick revision without replacing the detailed notes.

## J. Knowledge Assessment – Quiz

Create 10 meaningful short-answer questions covering the complete video.

Requirements:

- Each question should test understanding, not just memorization.
- Cover different chapters and topics.
- Include conceptual, technical, analytical, and practical questions.
- Avoid repetitive questions.
- Questions should be answerable using the study notes.

Provide a separate answer key after all questions.

Each answer should contain approximately 2–3 sentences and explain the underlying concept clearly.

## K. Essay and Discussion Questions

Suggest 5 detailed essay-format questions.

Requirements:

- Encourage critical thinking and deeper understanding.
- Cover major concepts and important discussions.
- Include analytical, comparative, and practical application questions.
- Do not provide answers or hints.

## L. Comprehensive Glossary

Create an alphabetical glossary of all important terms, abbreviations, acronyms, technical expressions, products, frameworks, and concepts mentioned in the video.

For each entry:

- Term or abbreviation.
- Full form, where applicable.
- Clear and detailed definition.
- Context in which it was used.
- Example, wherever useful.

Do not restrict the glossary to only basic terminology. Include advanced and domain-specific terms.

# 3. ACCURACY AND SOURCE INTEGRITY RULES

These rules are mandatory:

1. Use the YouTube video, transcript, and available source materials as the primary source of truth.
2. Never fabricate information, examples, statistics, quotations, URLs, or technical specifications.
3. Do not silently correct or reinterpret statements made by the instructor.
4. If a statement is ambiguous, explain the ambiguity rather than guessing.
5. If information is incomplete or unavailable, explicitly mention it.
6. Distinguish the instructor's statements from your own explanatory additions.
7. Preserve important context when simplifying technical explanations.
8. Do not remove repeated information when repetition provides additional explanation, emphasis, or a different example.
9. Do not claim that visual demonstrations were covered if they are not available in the source material.
10. Do not introduce external facts as if they were discussed in the video.

# 4. WRITING AND FORMATTING STANDARDS

- Write in clear, professional, easy-to-understand English.
- Explain complex concepts in simple language without sacrificing technical accuracy.
- Use detailed explanations rather than overly condensed bullet points.
- Use Markdown headings with a logical hierarchy.
- Use tables for comparisons and structured information.
- Use numbered lists for processes and workflows.
- Use code blocks for commands, code, and configurations.
- Highlight important concepts, warnings, and key takeaways.
- Expand abbreviations on first occurrence.
- Avoid unnecessary repetition and generic filler.

# 5. FINAL COMPLETENESS AND QUALITY CHECK

Before finalizing the notes, perform a completeness review against the available source.

Verify that:

- Every major topic and subtopic has been covered.
- The entire available transcript has been processed.
- Important examples and demonstrations are included.
- Technical details, figures, names, and comparisons are preserved.
- No important recommendations or conclusions are missing.
- The quiz covers the complete video.
- The answer key is separate from the questions.
- All five essay questions are included without answers.
- The glossary covers the important terminology.

If any section of the transcript could not be processed or information is unavailable, explicitly identify the limitation.

# FINAL EXPECTATION

Generate a comprehensive, chapter-wise study document that serves as a reliable substitute for revisiting the video for learning purposes.

**Prioritize completeness, accuracy, depth, clarity, and preservation of source information over brevity.**

Do not summarize away important details merely to make the output shorter.

## **Additional recommendations**

For better results with YouTube videos, especially technical tutorials, AI/ML courses, webinars, and long educational sessions, I recommend these practices:

| Area                  | Recommendation                                                  |
| --------------------- | --------------------------------------------------------------- |
| Transcript            | Ensure the complete transcript is imported                      |
| Long videos           | Process by logical chapters if the extension has output limits  |
| Timestamps            | Preserve timestamps for every major topic                       |
| Visual demonstrations | Include slides, screenshots, or source materials when available |
| Code tutorials        | Preserve exact commands, code, parameters and configurations    |
| Accuracy              | Separate instructor statements from AI-added explanations       |
| Final output          | Export to Markdown or Word for long-term study                  |

## **One important limitation**

No prompt can guarantee that absolutely nothing is missed if the Chrome extension supplies only a partial transcript, truncates the source, or does not provide access to visual content.

For the most reliable results, use this workflow:

1. **Import the complete YouTube video**

   Ensure the extension captures the complete transcript.
2. **Generate comprehensive chapter-wise notes**

   Use the master prompt above.
3. **Verify source coverage**

   Compare the notes against transcript chapters and timestamps.
4. **Generate revision material**

   Quiz, answer key, essay questions, glossary and key takeaways.
5. **Export and maintain study notes**

   Keep the original transcript and generated notes together.

**My recommendation:** Use this as your standard master prompt for all YouTube learning content. It is designed to work across technical courses, AI/ML, software engineering, finance, webinars, educational lectures, and general knowledge videos.
