# Mendelian Inheritance — Mice Monohybrid Cross (NetLogo)

An interactive NetLogo simulation of Mendelian inheritance (monohybrid cross) in mice coat color, originally from the [CTSI Mendelian Inheritance](https://sites.google.com/view/ctsi/models/mendelian-inheritance) curriculum (CT-STEM, Northwestern University).

## Files

- `index.html` — Standalone NetLogo Web export (ready for GitHub Pages).
- `mice_monohybridcross_2.nlogo` — Complete NetLogo model source file (openable in NetLogo Desktop or NetLogo Web).

## Choosing parent genotypes

Choose each parent phenotype (dark or light), then select a genotype (`AA`, `Aa`, or `aa`) or **Random**. Random preserves the original behavior: dark parents are assigned `AA` or `Aa` at random, and light parents are `aa`. Setup rejects phenotype/genotype conflicts and displays the selected parent genotypes above the mice.

## Hosting on GitHub Pages

1. Push the contents of this folder to a public GitHub repository.
2. In your repository on GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then click **Save**.
5. Your playable simulation will be live at `https://<your-username>.github.io/<repo-name>/`.

## Experiment plot

Press **Run an Experiment** to plot the cumulative dark-to-light offspring ratio after each completed trial. The x-axis shows completed trials; a point is omitted while the cumulative light-offspring count is zero. Press **Setup** to reset the plot and start a new experiment.

The ratio chart has additional vertical space so its automatically scaled y-axis can show more labeled tick marks.
