# Recipe: Reduce File Complexity

Target hotspot: [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/2a7c5e2d9d9a8927bbf0310c19804f2a0468a98a/static/js/html2pdf.bundle.min.js)
(complexity 1.0, centrality 0.6)

1. Read dependents: `grep -n 'static/js/html2pdf.bundle.min.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
