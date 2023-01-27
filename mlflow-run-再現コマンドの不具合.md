2年以上前に「--docker-args がないから再現できない」というIssueが立てられているが、全く音沙汰なし。


> This is my MLflow UI. As you can see, there is no --docker-args option, and I can't reproduce the experiment with this command. Of course, it works correctly when I add --docker-args option manually.

[\[BUG\] MLflow Projects: there is no --docker-args option in MLflow UI #3383](https://github.com/mlflow/mlflow/issues/3383)


(参考) 再現用コマンド に `-b` などを追加したPR

https://github.com/mlflow/mlflow/pull/2202

https://github.com/mlflow/mlflow/pull/6495

ざっとコードを追ってみた。

恐らく、Reactコンポーネントに `docker_args` や `build_image` に関する情報が渡されていないように見える。

そもそも情報が保持されていないので、フロントのコードをいじるだけでは無理そう。

コンソールで `mlflow run` を実行したときに、それらの情報を変数に格納する所から実装しないといけないかもしれない。


Run詳細画面のUIは [`RunView.js`](https://github.com/mlflow/mlflow/blob/master/mlflow/server/js/src/experiment-tracking/components/RunView.js) にReactコンポーネントとして書かれている。

RunView.js の `getRunCommand()` メソッドで `mlflow run ...` コマンドを再構築している。

Reactのコンポーネントは `props` というデータの入力を受け取って、UIに表示する。

RunViewに渡されるpropsの内容は以下のように定義されている。


```
export class RunViewImpl extends Component {
  static propTypes = {
    runUuid: PropTypes.string.isRequired,
    run: PropTypes.object.isRequired,
    experiment: PropTypes.instanceOf(Experiment).isRequired,
    experimentId: PropTypes.string.isRequired,
    comparedExperimentIds: PropTypes.arrayOf(PropTypes.string),
    hasComparedExperimentsBefore: PropTypes.bool,
    params: PropTypes.object.isRequired,
    tags: PropTypes.object.isRequired,
    latestMetrics: PropTypes.object.isRequired,
    getMetricPagePath: PropTypes.func.isRequired,
    runDisplayName: PropTypes.string.isRequired,
    runName: PropTypes.string.isRequired,
    handleSetRunTag: PropTypes.func.isRequired,
    setTagApi: PropTypes.func.isRequired,
    deleteTagApi: PropTypes.func.isRequired,
    modelVersions: PropTypes.arrayOf(PropTypes.object),
    intl: PropTypes.shape({ formatMessage: PropTypes.func.isRequired }).isRequired,
    notificationContextHolder: PropTypes.node.isRequired,
    notificationAPI: PropTypes.object.isRequired,
  };
```

この中で `mlflow run` コマンドの再現に使われているのは `params` と `tags` の2つ。

エントリーポイント(GitレポURL) や、コミットID などの情報は `tags` に、

`-P` のパラメータ情報は `params` に保持されている。

この `tags` というのは、`mlflow run` 実行時に `tracking.MlflowClient().set_tag()` によって記録されているメタデータ。

MLflow UI で確認できる ↓の "Tags" と同じものかと思ったが、別物だった。

![image](/uploads/5a0f4f41506e2664c8fd385afb35a661/image.png)

この `tags` というメタデータにはどんな情報が含まれているか確認するため、以下のコードを実行。

```
import mlflow
import pprint

TRACKING_URI = "http://dgx-s.fixstars.com:5000/"
RUN_ID = "7d539b832a3f42aa826d8facff216314"

client = mlflow.tracking.MlflowClient(
    tracking_uri=TRACKING_URI
)

run = client.get_run(
    run_id=RUN_ID
)

pprint.pprint(run.to_dictionary())
```


結果:

```
'tags': {'mlflow.docker.image.id': 'sha256:91e2070d5cbc7072f0fb5dc79796aadd21e19ca90d5d75da05e7daafd6d82e77',
                   'mlflow.docker.image.uri': 'rl-mlflow:d5c7154',
                   'mlflow.gitRepoURL': 'ssh://git@gitlab.fixstars.com:8022/tech/reinforcement-learning-mlflow.git',
                   'mlflow.log-model.history': '[{"run_id": '
                                               '"7d539b832a3f42aa826d8facff216314", '
                                               '"artifact_path": "model", '
                                               '"utc_time_created": '
                                               '"2023-01-24 22:44:38.057796", '
                                               '"flavors": {"pytorch": '
                                               '{"model_data": "data", '
                                               '"pytorch_version": "1.11.0", '
                                               '"code": null}, '
                                               '"python_function": '
                                               '{"pickle_module_name": '
                                               '"mlflow.pytorch.pickle_module", '
                                               '"loader_module": '
                                               '"mlflow.pytorch", '
                                               '"python_version": "3.7.12", '
                                               '"data": "data", "env": '
                                               '"conda.yaml"}}, "model_uuid": '
                                               '"744df18cca0143a693ed4d979f732d34", '
                                               '"mlflow_version": "1.30.0"}, '
                                               '{"run_id": '
                                               '"7d539b832a3f42aa826d8facff216314", '
                                               '"artifact_path": "model", '
                                               '"utc_time_created": '
                                               '"2023-01-24 22:54:45.251945", '
                                               '"flavors": {"pytorch": '
                                               '{"model_data": "data", '
                                               '"pytorch_version": "1.11.0", '
                                               '"code": null}, '
                                               '"python_function": '
                                               '{"pickle_module_name": '
                                               '"mlflow.pytorch.pickle_module", '
                                               '"loader_module": '
                                               '"mlflow.pytorch", '
                                               '"python_version": "3.7.12", '
                                               '"data": "data", "env": '
                                               '"conda.yaml"}}, "model_uuid": '
                                               '"70da93c1a07a422bbd5ca76a720bf1e9", '
                                               '"mlflow_version": "1.30.0"}, '
                                               '{"run_id": '
                                               '"7d539b832a3f42aa826d8facff216314", '
                                               '"artifact_path": "model", '
                                               '"utc_time_created": '
                                               '"2023-01-24 23:04:50.825425", '
                                               '"flavors": {"pytorch": '
                                               '{"model_data": "data", '
                                               '"pytorch_version": "1.11.0", '
                                               '"code": null}, '
                                               '"python_function": '
                                               '{"pickle_module_name": '
                                               '"mlflow.pytorch.pickle_module", '
                                               '"loader_module": '
                                               '"mlflow.pytorch", '
                                               '"python_version": "3.7.12", '
                                               '"data": "data", "env": '
                                               '"conda.yaml"}}, "model_uuid": '
                                               '"3fc0d045c7cb47ba8e34da096e8b52b3", '
                                               '"mlflow_version": "1.30.0"}, '
                                               '{"run_id": '
                                               '"7d539b832a3f42aa826d8facff216314", '
                                               '"artifact_path": "model", '
                                               '"utc_time_created": '
                                               '"2023-01-24 23:10:52.442159", '
                                               '"flavors": {"pytorch": '
                                               '{"model_data": "data", '
                                               '"pytorch_version": "1.11.0", '
                                               '"code": null}, '
                                               '"python_function": '
                                               '{"pickle_module_name": '
                                               '"mlflow.pytorch.pickle_module", '
                                               '"loader_module": '
                                               '"mlflow.pytorch", '
                                               '"python_version": "3.7.12", '
                                               '"data": "data", "env": '
                                               '"conda.yaml"}}, "model_uuid": '
                                               '"79c9277e5d9a46d68e49ebb14155913b", '
                                               '"mlflow_version": "1.30.0"}]',
                   'mlflow.project.backend': 'local',
                   'mlflow.project.entryPoint': 'main',
                   'mlflow.project.env': 'docker',
                   'mlflow.runName': 'enthused-slug-83',
                   'mlflow.source.git.commit': 'd5c71547bf3283d45ae3b04bf4a8f33186d896ac',
                   'mlflow.source.git.repoURL': 'ssh://git@gitlab.fixstars.com:8022/tech/reinforcement-learning-mlflow.git',
                   'mlflow.source.name': 'ssh://git@gitlab.fixstars.com:8022/tech/reinforcement-learning-mlflow.git',
                   'mlflow.source.type': 'PROJECT',
                   'mlflow.user': 'tomoshi.iiyama'}},
```


`tags` 変数と　MLflow UI で確認できる Tags は別物かと思ったが、実質同じだった。

`mlflow.` から始まるタグをUI側で表示を分けているだけ。

UI上から試しにTagを追加した。
`mlflow.test` は特別扱いされるので表示されないが、`mmlflow.test` は一般のタグとして表示される。

![image](/uploads/8f30ac284e588287de6e8855bbb4db7f/image.png)

# 方針

## mlflow run 実行時にdocker_argsをタグに格納する

[`projects/__init__.py`](https://github.com/mlflow/mlflow/blob/master/mlflow/projects/__init__.py) 内の関数 `def _run()` のどこかで docker_args と build_image を タグの中に記録する。

イメージ:
```py
tracking.MlflowClient().set_tag(
    submitted_run.run_id, MLFLOW_PROJECT_DOCKER_ARGS, docker_args
)
tracking.MlflowClient().set_tag(
    submitted_run.run_id, MLFLOW_PROJECT_BUILD_IMAGE, build_image
)
```

`MLFLOW_PROJECT_DOCKER_ARGS` などの変数は `utils/mlflow_tags.py` で新たに定義する。

```
MLFLOW_PROJECT_DOCKER_ARGS = "mlflow.project.dockerArgs"
```

これでReact側のprops.tagsまで情報が届くはず。

## Reactでtagsからdocker_argsを取り出す

[Utils.js](https://github.com/mlflow/mlflow/blob/master/mlflow/server/js/src/common/utils/Utils.js) で tags から docker_args を取得するゲッターを用意する。

```js
static dockerArgsTag = 'mlflow.project.dockerArgs';

static getDockerArgs(runTags) {
    const dockerArgs = runTags[Utils.dockerArgsTag];
    if (dockerArgs) {
        return dockerArgs.value;
    }
    return '';
}
```

## mlflow run コマンドの文字列を再構築する

[`RunView.js`](https://github.com/mlflow/mlflow/blob/master/mlflow/server/js/src/experiment-tracking/components/RunView.js) の `getRunCommand()`

```js
if (Utils.getSourceType(tags) === 'PROJECT') {
    if (dockerArgs) {
        Object.value(docker_args).forEach((arg) => {
          runCommand += ' -A ' + shellEscape(arg.key + '=' + arg.value)
        });
    }
}

```


懸念:

複数あるdocker_args (dict型) をどうやってTagに格納するか


