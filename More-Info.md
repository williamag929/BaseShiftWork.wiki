| Company Settings | AGENT.md | ✅ Exists |

---

## Additional Resources

### Supplementary Documentation
- **BIOMETRIC_AUTH.md** - Biometric authentication implementation (Mobile)
- **WEBHOOK_INTEGRATION.md** - Webhook setup and usage
- **PUSH_NOTIFICATIONS.md** - Push notification configuration
- **MCP_FUTURE_FEATURES.md** - Planned MCP features
- **MOBILE_FEATURES_SUMMARY.md** - Mobile feature completion summary
- **MCP_SERVER.md** - Python MCP server architecture

### Component-Specific
- **ShiftWork.Mobile/MOBILE_AGENT.md** - Mobile-specific agent guide
- **ShiftWork.Mobile/SETUP.md** - Mobile setup instructions
- **ShiftWork.Mobile/FEATURES_COMPLETE.md** - Completed mobile features

---

## Wiki Update Instructions

### Manual Wiki Population Steps

1. **Access the Wiki**
   - Navigate to: https://github.com/williamag929/BaseShiftWork/wiki
   - Click "Create the first page" or edit existing pages

2. **Create Home Page**
   - Use content from "Home (Wiki Landing Page)" section above
   - Source: README.md

3. **Create Each Recommended Page**
   - Follow the structure in "Recommended Wiki Pages" section
   - Copy and adapt content from source files listed
   - Maintain internal wiki links using format: `[Link Text](Page-Name)`

4. **Create Sidebar Navigation**
   - Create a page named `_Sidebar`
   - Add navigation links to all wiki pages
   - Group by category (Getting Started, Development, Features, etc.)

5. **Create Footer** (Optional)
   - Create a page named `_Footer`
   - Add copyright, version, and last updated information

### Sidebar Structure Example

```markdown
**Getting Started**
- [Home](Home)
- [Quick Start](Quick-Start)
- [Architecture](Architecture)

**Development**
- [Backend Development](Backend-Development)
- [Web Development](Web-Development)
- [Mobile Development](Mobile-Development)

**API & Features**
- [API Reference](API-Reference)
- [Features Guide](Features-Guide)

**Agent & Integration**
- [Agent & MCP Guide](Agent-MCP-Guide)
- [GitHub Issues](GitHub-Issues)
- [GitHub MCP](GitHub-MCP)

**Contributing**
- [Contributing Guide](Contributing)
- [Security](Security)
```

---

## Maintenance Notes

### Keeping Wiki in Sync

When documentation files are updated in the repository:

1. **Monitor Changes**
   - Watch for updates to any source files listed in "Documentation File Mapping"
   - Review PRs that modify documentation files

2. **Update Wiki**
   - Manually update corresponding wiki pages
   - Maintain link integrity
   - Update "Last Updated" timestamps

3. **Cross-Reference Validation**
   - Periodically verify all internal links work
   - Ensure external links (to repo files) are valid
   - Check that code examples are still current

### Wiki Automation (Future Enhancement)

Consider implementing:
- GitHub Action to sync wiki from documentation files
- Automated link validation
- Version tracking in wiki
- Change notifications

---

## Contact & Support

For questions about wiki content or structure:
- Create an issue with label `documentation`
- Reference this WIKI_CONTENT_GUIDE.md
- Tag with priority level if urgent

---

**Document Version:** 1.0  
**Last Updated:** February 17, 2026  
**Maintained By:** ShiftWork Team