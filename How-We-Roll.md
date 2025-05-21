Here's a professional, easy-to-follow "How We Roll" page for your **Software Development Lifecycle**, based on your process:

---

# 🌀 How We Roll: Software Development Lifecycle

Welcome to our team’s guide for moving work from idea to production. This document outlines our step-by-step development process to keep everything smooth, transparent, and efficient. If you're ever unsure what to do next, refer to this guide.

---

## 🛠️ 1. Picking Up Work

* When you're available to start new work, check in on **Slack**.
* If nothing urgent is pending, head over to the [[Notion Project Board](https://www.notion.so/1fa0d102d049802f8afaede698a7f7d1?v=1fa0d102d049807d8a02000ccb87ea96)](https://www.notion.so/1fa0d102d049802f8afaede698a7f7d1?v=1fa0d102d049807d8a02000ccb87ea96).
* Pull the topmost card from the **TODO** column.

---

## 📋 2. Understand the Task

* Review the card’s content carefully.
* Have questions? Reach out to the right people:

  * **Business**: Sam or Matt
  * **Design**: Amanda
  * **Technical**: John or Dylan
* Document questions and answers **in the card comments** on Notion whenever possible.
* Use **Slack only to notify** others of open questions or request input.

---

## ✍️ 3. Claim and Start

* Add your name to the card.
* Move the card to the **In Progress** column.

---

## 🌿 4. Set Up Your Branch

* Pull the latest changes from `main`.
* Create a new feature branch using the task ID from the card:

  ```bash
  git checkout -b TASK-3
  ```

---

## 🚦 5. Ready for Review

* When the work is complete:

  * Pull and rebase against `main`.
  * Squash commits into a **single feature commit**.
  * Include a short, descriptive title and a body with a **link to the Notion card**.
* Move the card to **Needs Review** on Notion.

---

## 🧑‍🔬 6. Request Feedback

* Add the **Needs Review** label to your pull request.
* Post in **Slack** to request reviewers.

---

## 💬 7. Handle Review Feedback

* Keep technical conversations in the **pull request comments**.
* After making changes:

  * Remove the **Needs Review** label.
  * Address all comments.
  * Re-add the **Needs Review** label and re-solicit feedback.

---

## 🧪 8. QA Time

* Once approved, squash your commits again and push to the `staging` branch.
* Move the card to **In QA** on Notion.

---

## 🔁 9. Iterate if Needed

* Gather feedback from **QA and business stakeholders**.
* If changes are needed:

  * Make a new commit.
  * Repeat the review process.
  * Once re-approved, **cherry-pick** the updated commit into `staging`.

---

## 🚀 10. Ship It

* After testing is complete and the feature is greenlit:

  * Squash commits.
  * **Cherry-pick to the `product` branch** for deployment.

---

## 🔍 11. Final Check & Done

* Perform a **smoke test** on production.
* If everything checks out, move the card to **DONE** in Notion.

---

This guide is your go-to for building and shipping high-quality work. Stick to the flow, ask questions when needed, and document along the way.

Let’s build great things!

---

Would you like this turned into a Notion page or formatted as a PDF/Markdown for sharing?