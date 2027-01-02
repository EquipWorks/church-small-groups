<p align="center">
  <a href="https://equipworks.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-small-groups-dark.webp">
      <img src="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-small-groups-light.webp" width="100%" alt="Open-source small group management for churches, an EquipWorks project">
    </picture>
  </a>
</p>

# Open-source small group management for churches

<p align="center">
  <a href="https://demo.church4christ.org/en/sandbox"><b>Live demo</b></a> ·
  <a href="https://github.com/EquipWorks/church4christ">Church4Christ</a> ·
  <a href="https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/setup.md">Setup guide</a> ·
  <a href="#中文简介">中文简介</a> ·
  <a href="https://equipworks.org">EquipWorks</a>
</p>

[![Release](https://img.shields.io/badge/release-v1.9.4-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/releases/tag/v1.9.4)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-317c67?labelColor=143c35)](LICENSE)
[![13 languages](https://img.shields.io/badge/languages-13-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/i18n.md)
[![Runs on Cloudflare Workers](https://img.shields.io/badge/runs%20on-Cloudflare%20Workers-416889?labelColor=143c35)](https://workers.cloudflare.com/)

**A home for your church's small groups: a public directory, join requests, recurring meetings, and attendance taken from an emailed checklist.**

This repository is the **Small Groups** edition of [Church4Christ](https://github.com/EquipWorks/church4christ), an open-source
church management system and website. It contains no separate code: the quick start below
installs Church4Christ v1.9.4 with only the Small Groups features switched on (Fellowships, Groups, People & Households).
Everything else stays off until you turn it on.

## What you get

- **Public and private groups.** Public groups appear in the directory; private groups are invisible to anyone who is not a member.
- **Join requests.** A visitor creates an account with just a name and email (a code by email, no password) and taps Request to join; a group leader approves or declines.
- **Group leaders run their own group.** Roster, requests, the public/private switch, and meetings all live on one manage page, with no admin-area access needed.
- **Members without email still count.** Search first; the search finds only active profiles. If it finds nobody, add the person by name only. That always works, also for a second group. An email that already belongs to somebody adds no member. Somebody who should sign in creates an account first: signing up later with an email that was already entered here does not give an account at once.
- **Recurring meetings.** Weekly, every other week, or monthly meetings are put on the calendar automatically.
- **Attendance without homework.** After a tracked meeting, leaders get an email link to a simple checklist; tick who came and save.
- **Involvement history.** Each person's profile shows their groups and attendance.
- **A fellowship directory** for larger fellowships alongside small groups. Its entries are Markdown files in the project, not edited in the admin area.
- **13 interface languages** throughout, including English and Chinese.

## Screenshots

![The public small groups directory](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/groups/directory.png)

![Creating groups and assigning group leaders](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/admin/groups.png)

![The attendance checklist a group leader fills in after a meeting](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/groups/member-checklist.png)

![The fellowship directory](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/public/fellowships.png)

## Try the live demo

Open the [public sandbox](https://demo.church4christ.org/en/sandbox). Open **Groups** in the site menu to see the public directory, then choose **Administrator** and open **Groups** in the admin menu. All data is fictional and resets every night.

## Quick start

You need [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/) 26.14.0 or newer.
These commands work in macOS and Linux terminals and in Windows PowerShell.

```bash
git clone --depth 1 --branch v1.9.4 https://github.com/EquipWorks/church4christ.git my-church
cd my-church
npm ci
npm run onboard -- --preset small-groups
```

`npm run onboard` opens a local form in your browser for your church's name, colors, logo,
and first administrator, with the Small Groups features already checked. Save the form, press
Ctrl+C in the terminal, then apply it and start the site:

```bash
node scripts/setup/index.mjs --preferences .church/preferences.json --yes --dry-run
node scripts/setup/index.mjs --preferences .church/preferences.json --yes
npm run dev
```

Prefer the terminal only? Run `npm run setup -- --mode local --preset small-groups`
instead of the form and answer the prompts.

Open the address the installer prints (usually `http://localhost:4321`). On your own
computer, `npm run dev` signs you in automatically as the first administrator, because setup
writes that email as `AUTH_DEV_BYPASS_EMAIL` in `.dev.vars`. To test the real sign-in, remove
that line, restart, and request a link: it prints to the terminal instead of being emailed.

## Good to know

- Group events with public sign-up use the Registration feature, which is off here; turn it on later in **Settings → Modules**. Free events run on the default Cloudflare D1 database; only paid events need Supabase and Stripe.
- Attendance emails need an email provider and are sent on a schedule, only by a deployed site. On your own computer, a signed-in group leader opens the same checklist from the group's manage page. The code for a new account is not shown in the terminal, so test sign-up on a deployed site.

## Grow into the full system

This is the complete Church4Christ codebase with a focused starting point. When you are
ready, an administrator can turn on more features (sermons, events, volunteers, groups,
check-in, and more) in **Settings → Modules**, without reinstalling. Upgrades follow the
main repository's [upgrade guide](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/upgrade.md).

## Learn more

- [Small groups](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/features/groups.md)
- [People & households](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/features/people-households.md)
- [Putting it online with Cloudflare](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/setup.md)

## 中文简介

### 开源教会小组管理系统

为教会小组建一个家：公开小组目录、加入申请、定期聚会，聚会后用邮件里的清单点名。

- 公开或私密小组：公开小组列在目录里，私密小组对非成员完全不可见。
- 访客用姓名和邮箱注册，输入邮件里的验证码（无需密码）即可申请加入，由组长通过或拒绝。
- 组长在一个管理页面处理名单、申请、公开/私密设置和聚会，不需要后台权限。
- 没有邮箱的成员也可以加入。请先搜索，搜索只会找到启用中的档案；找不到时，只用姓名添加即可，这样总是可行，加入第二个小组也一样。如果填写的邮箱已经属于某个人，就不会加入新成员。需要登录的人请先创建账户；如果邮箱已在这里填写过，之后再用它注册不会立即得到账户。
- 每周、隔周或每月的定期聚会自动排进日历。
- 开启点名的聚会结束后，组长会收到点名清单的邮件链接，勾选到场的人并保存即可。
- 每个人的档案会显示参加过的小组和出席记录。
- 附带团契目录，适合较大的团契；内容是项目里的 Markdown 文件，不在后台编辑。
- 支持 13 种界面语言（含中英文）。

#### 使用前请了解

- 小组的公开报名活动使用「活动报名」功能，此版本预设关闭，以后可以在「设置 → 功能模块」里开启。免费活动用默认的 Cloudflare D1 数据库即可，只有付费活动才需要 Supabase 和 Stripe。
- 点名邮件需要邮件服务商，并按时间表发送，只有已部署的网站才会寄出。在自己的电脑上，已登录的组长可以从小组的管理页面打开同一份清单。新账户的验证码不会显示在终端里，请在已部署的网站上测试注册。

本仓库是 [Church4Christ](https://github.com/EquipWorks/church4christ) 的单一功能版本，不包含另外的代码。按上面的快速开始安装后，
得到的是完整的 Church4Christ v1.9.4，只预先开启了这一组功能；以后可以在「设置 → 功能模块」里开启更多功能。

在自己的电脑上运行 `npm run dev` 时，网站会自动以首位管理员的身份登录，因为安装程序已把该邮箱写入 `.dev.vars` 的 `AUTH_DEV_BYPASS_EMAIL`。
要测试真正的登录，请删除这一行、重新启动并申请登录链接；链接会显示在终端里，不会寄出邮件。

Church4Christ 是 [EquipWorks](https://equipworks.org/cn) 的项目。EquipWorks 是一个以 AI 为原生开发方式的基督教技术事工，目前仍处于组织筹建阶段。

## Contributing

All the code lives in the main repository. Please open [issues and questions](https://github.com/EquipWorks/church4christ/issues)
there, and read its [contributing guide](https://github.com/EquipWorks/church4christ/blob/main/CONTRIBUTING.md) before you send a
pull request.

## Security

Please report a security problem privately, through
[GitHub's private report form](https://github.com/EquipWorks/church4christ/security/advisories/new), not in a public issue.

## License

[GNU GPL v3](LICENSE), the same license as Church4Christ.

## About EquipWorks

Church4Christ and its editions are a project of [EquipWorks](https://equipworks.org), an
AI-native Christian technology ministry that equips churches, Christian ministries, and
individuals with free and open-source technology to serve God’s Kingdom. EquipWorks is in its
organizational formation stage.

[All projects](https://equipworks.org/portfolio) · [How we work](https://equipworks.org/how-we-work) · [Get involved](https://equipworks.org/get-involved)
