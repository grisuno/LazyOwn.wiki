# Recipe: Reduce File Complexity

Target hotspot: [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/static/js/html2pdf.bundle.min.js)
(complexity 1.0, centrality 0.6)

1. Read dependents: `grep -n 'static/js/html2pdf.bundle.min.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
