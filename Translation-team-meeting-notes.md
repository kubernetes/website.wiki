# K8s i18n implementation working group

## 9 October 2017

### Attendees
- [Andrew Chen](https://github.com/chenopis)
- Julia Han
- [Deepak Vij](https://github.com/deepak-vij)
- [Dhilip Khumars](https://github.com/dhilipkumars)
- [Zach Corleissen](https://github.com/zacharysarah)

### Agenda
- Consensus on what we’re implementing
  - Before we can implement a language selector, we need to move https://github.com/k8smeetup/k8smeetup.github.io into https://github.com/kubernetes/kubernetes-docs-cn.
    - Do this first? (Yes.)
    - Action items: List of people who need write permissions to repo (add as collaborators) 
    - Members need to join Kubernetes org
    - Create branches for different languages on an entirely new repo?
      - Decide infrastructure first; moving repo contents is an interim step towards best practices.
      - Branches or directories for translated content?
        - Invite OpenStack i18n contributors to present
        - Compile a list of questions beforehand
    - Create repo inside of kubernetes/incubator?
      - No; ultimately translation results should live inside of docs repo
    - Cutover date: 6 November 2017
      - Preserving translator credibility: 
        - GitHub preserves individual contributor statistics
        - Julia's team tracks contributor stats in a separate spreadsheet
      - How much time does Julia’s team need? (Julia: 1 month)
- Andrew: Propose renaming docs repo to? 
  - “Docs” 😄

### Action Items
Responsible | Item | Done
------------|------|-----
Deepak, Dhilip, Julia | Send to Andrew Chen: a list of collaborators and admins who need write access | 
Deepak, Dhilip, Julia | Consult on how to move contents between repositories (Julia will open "the mother of all PRs") | 
Andrew | Add repo collaborators/admins to interim translation repo | 
Andrew | Perform repo cutover on 6 November 2017 | 
Zach | Set up a wiki page for meeting notes | ✔️ 
Zach | Set up a Q&A with OpenStack 18n contributors | 
Zach | Set up a wiki page for OpenStack i18n questions | ✔️ 
Zach | Monthly i18n meeting: add an agenda item for translation repo cutover go/no go | 