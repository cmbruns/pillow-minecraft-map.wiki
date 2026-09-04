Release checklist

 * [ ] Run tests
 * [ ] Update version in `pyproject.toml`
 * [ ] Commit changes and sync with origin
 * [ ] `cd pillow-minecraft-map`
 * [ ] `rm dist/*`
 * [ ] `python -m build`
 * [ ] `twine check dist/*`
 * [ ] `twine upload dist/*`
 * [ ] Review https://pypi.org/project/pillow-minecraft-map/
 * [ ] Create git tag like "v1.0.1"
 * [ ] Push to origin INCLUDING TAGS
 * [ ] Create release at https://github.com/cmbruns/pillow-minecraft-map/releases/new
