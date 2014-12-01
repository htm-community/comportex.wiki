Let's use the REPL to run the `directional-steps-1d` demo ([blog post](http://floybix.github.io/2014/07/11/visualization-driven-development-of-the-cortical-learning-algorithm), [comportexviz](http://floybix.github.io/assets/2014-07-11/signal_steps.html)).

As described in README.md, start a REPL:
```
lein repl
```

Now, in the REPL, let's load the demo code and a couple other namespaces that we'll use.
```clojure
(require '[org.nfrac.comportex.demos.directional-steps-1d :as demo]
         '[org.nfrac.comportex.core :as core]
         '[org.nfrac.comportex.protocols :as p])
;= nil
(use 'clojure.pprint)
;= nil
```

We're now equipped to create a model:
```clojure
(def model (demo/n-region-model 2))
;= #'user/model
```

You can explore the model.

```clojure
(pprint model)
;{:ff-deps-map {:r1 [:r0], :r0 [:input]},
; :fb-deps-map {:input (:r0), :r0 (:r1)},
; :strata [#{:input} #{:r0} #{:r1}],
; :inputs-map
; {:input
;  {:encoder
;   #<encoders$encat$reify__12441 org.nfrac.comportex.encoders$encat$reify__12441@74491af2>,
;   :motor-encoder nil,
;   :value nil}},
; :regions-map
; {:r0
;  {:layer-3
;   {:spec
;    {:boost-overlap-duty-ratio 0.001,
;     :ff-perm-connected 0.2,
;     :ff-perm-init 0.16,
;     :distal-punish? true,
;     :global-inhibition? false,
;     :seg-new-synapse-count 12,
;     :max-segments 5,
;     :distal-perm-dec 0.01,
;     :boost-active-duty-ratio 0.001,
;     :lateral-synapses? true,
;     :distal-perm-connected 0.2,
;     :seg-learn-threshold 7,
;     :seg-stimulus-threshold 9,
;     :column-dimensions [500],
;     :distal-vs-proximal-weight 0,
;     :ff-init-frac 0.3,
;     :distal-perm-inc 0.05,
;     :seg-max-synapse-count 18,
;     :distal-topdown-dimensions [500 4],
;     :use-feedback? false,
;     :ff-grow-and-die? false,
;     :distal-motor-dimensions [0],
;     :max-boost 2.0,
;     :ff-potential-radius 0.2,
;     :ff-perm-inc 0.05,
;     :activation-level 0.04,
;     :ff-perm-dec 0.01,
;     :input-dimensions [300],
;     :depth 4,
;     :inhibition-base-distance 1,
;     :ff-grow-up-to-count 15,
;     :duty-cycle-period 100000,
;     :ff-max-synapse-count 1000,
;     :spontaneous-activation? false,
;     :distal-perm-init 0.16,
;     :ff-stimulus-threshold 3},
;    :topology {:size 500},
;    :input-topology {:size 300},
;    :inh-radius 37,
;    :proximal-sg
;    {:syns-by-target
;     [{60 0.21603871114087772,
;       1 0.1507332955182753,
;       54 0.1891110117047839,
;       ...}
;      {7 0.14529852962136158,
;       59 0.1538485446249722,
;       55 0.14189596022338027,
;       ...}
;      {59 0.17414824279631094,
;       58 0.20180183899419046,
;       27 0.1041060035677364,
;       ...}
;      ...],
;     :targets-by-source
;     [#{7 27 39 ...} #{59 24 99 ...} #{48 93 47 ...} ...],
;     :pcon 0.2,
;     :max-syns 1000,
;     :cull-zeros? false},
;    :distal-sg
;    {:raw-sg
;     {:syns-by-target [{} {} {} ...],
;      :targets-by-source [#{} #{} #{} ...],
;      :pcon 0.2,
;      :max-syns 18,
;      :cull-zeros? true},
;     :depth nil,
;     :max-segs 5,
;     :src->i
;     #<core$partial$fn__4228 clojure.core$partial$fn__4228@789e26d8>,
;     :i->src
;     #<core$partial$fn__4228 clojure.core$partial$fn__4228@44bc3db3>,
;     :tgt->i
;     #<core$partial$fn__4230 clojure.core$partial$fn__4230@3e075f29>,
;     :i->tgt
;     #<core$partial$fn__4230 clojure.core$partial$fn__4230@372616d7>},
;    :state
;    {:ff-bits nil,
;     :signal-ff-bits nil,
;     :overlaps nil,
;     :proximal-exc nil,
;     :proximal-sig-exc nil,
;     :active-cols #{},
;     :burst-cols nil,
;     :active-cells #{},
;     :signal-cells nil,
;     :learn-cells #{}},
;    :prior-state
;    {:ff-bits nil,
;     :signal-ff-bits nil,
;     :overlaps nil,
;     :proximal-exc nil,
;     :proximal-sig-exc nil,
;     :active-cols #{},
;     :burst-cols nil,
;     :active-cells #{},
;     :signal-cells nil,
;     :learn-cells #{}},
;    :pred-state {:distal-exc {}, :pred-cells #{}},
;    :prior-pred-state {:distal-exc {}, :pred-cells #{}},
;    :boosts [1.0 1.0 1.0 ...],
;    :active-duty-cycles [0.0 0.0 0.0 ...],
;    :overlap-duty-cycles [0.0 0.0 0.0 ...]},
;   :uuid #uuid "52056c66-e42a-4533-afac-2f0e98b692ab",
;   :step-counter 0},
;  :r1
;  {:layer-3
;   {:spec
;    {:boost-overlap-duty-ratio 0.001,
;     :ff-perm-connected 0.2,
;     :ff-perm-init 0.16,
;     :distal-punish? true,
;     :global-inhibition? false,
;     :seg-new-synapse-count 12,
;     :max-segments 5,
;     :distal-perm-dec 0.01,
;     :boost-active-duty-ratio 0.001,
;     :lateral-synapses? true,
;     :distal-perm-connected 0.2,
;     :seg-learn-threshold 7,
;     :seg-stimulus-threshold 9,
;     :column-dimensions [500],
;     :distal-vs-proximal-weight 0,
;     :ff-init-frac 0.3,
;     :distal-perm-inc 0.05,
;     :seg-max-synapse-count 18,
;     :distal-topdown-dimensions [0],
;     :use-feedback? false,
;     :ff-grow-and-die? false,
;     :distal-motor-dimensions [0],
;     :max-boost 2.0,
;     :ff-potential-radius 0.2,
;     :ff-perm-inc 0.05,
;     :activation-level 0.04,
;     :ff-perm-dec 0.01,
;     :input-dimensions [500 4],
;     :depth 4,
;     :inhibition-base-distance 1,
;     :ff-grow-up-to-count 15,
;     :duty-cycle-period 100000,
;     :ff-max-synapse-count 1000,
;     :spontaneous-activation? false,
;     :distal-perm-init 0.16,
;     :ff-stimulus-threshold 3},
;    :topology {:size 500},
;    :input-topology {:width 500, :height 4},
;    :inh-radius 44,
;    :proximal-sg
;    {:syns-by-target
;     [{74 0.14490995463998965,
;       273 0.2318342722866167,
;       233 0.22922172568091106,
;       ...}
;      {275 0.19968994305455995,
;       287 0.11620547925796301,
;       70 0.14500962166411327,
;       ...}
;      {0 0.11354725053599148,
;       275 0.18747372848461014,
;       65 0.18325076504798776,
;       ...}
;      ...],
;     :targets-by-source
;     [#{7 69 48 ...} #{85 39 4 ...} #{0 86 24 ...} ...],
;     :pcon 0.2,
;     :max-syns 1000,
;     :cull-zeros? false},
;    :distal-sg
;    {:raw-sg
;     {:syns-by-target [{} {} {} ...],
;      :targets-by-source [#{} #{} #{} ...],
;      :pcon 0.2,
;      :max-syns 18,
;      :cull-zeros? true},
;     :depth nil,
;     :max-segs 5,
;     :src->i
;     #<core$partial$fn__4228 clojure.core$partial$fn__4228@1252f425>,
;     :i->src
;     #<core$partial$fn__4228 clojure.core$partial$fn__4228@69f5630d>,
;     :tgt->i
;     #<core$partial$fn__4230 clojure.core$partial$fn__4230@6d0f970d>,
;     :i->tgt
;     #<core$partial$fn__4230 clojure.core$partial$fn__4230@6a18b4d5>},
;    :state
;    {:ff-bits nil,
;     :signal-ff-bits nil,
;     :overlaps nil,
;     :proximal-exc nil,
;     :proximal-sig-exc nil,
;     :active-cols #{},
;     :burst-cols nil,
;     :active-cells #{},
;     :signal-cells nil,
;     :learn-cells #{}},
;    :prior-state
;    {:ff-bits nil,
;     :signal-ff-bits nil,
;     :overlaps nil,
;     :proximal-exc nil,
;     :proximal-sig-exc nil,
;     :active-cols #{},
;     :burst-cols nil,
;     :active-cells #{},
;     :signal-cells nil,
;     :learn-cells #{}},
;    :pred-state {:distal-exc {}, :pred-cells #{}},
;    :prior-pred-state {:distal-exc {}, :pred-cells #{}},
;    :boosts [1.0 1.0 1.0 ...],
;    :active-duty-cycles [0.0 0.0 0.0 ...],
;    :overlap-duty-cycles [0.0 0.0 0.0 ...]},
;   :uuid #uuid "19f3ba60-2226-4dd3-886b-5b84fcc5d8b3",
;   :step-counter 0}},
; :uuid->id
; {#uuid "19f3ba60-2226-4dd3-886b-5b84fcc5d8b3" :r1,
;  #uuid "52056c66-e42a-4533-afac-2f0e98b692ab" :r0}}
;= nil
```

There are also generic functions in the protocols namespace to work with some of these values.

Use `column-state-freqs` for a summary.
```clojure
(core/column-state-freqs (:r0 (:regions-map model)))
;= {:size 1000, :timestep 0, :active-predicted 0, :active 0, :predicted 0}
```

Before we move on and run the model, let's examine the input.
```clojure
demo/initial-input-val
;= [:up 0]
(demo/input-transform demo/initial-input-val)
;= [:up 1]
(demo/input-transform (demo/input-transform demo/initial-input-val))
;= [:up 0]
```

Note that `input-transform` is nondeterministic. Let's look at sequences of transforms.
```clojure
(def the-inputs (iterate demo/input-transform demo/initial-input-val))
#'user/the-inputs
(pprint (take 10 the-inputs))
; ([:up 0]
;  [:down 1]
;  [:down 0]
;  [:up 0]
;  [:down 1]
;  [:up 0]
;  [:up 1]
;  [:up 2]
;  [:down 3]
;  [:up 2]
;  [:down 3])
;= nil
```

Now let's see these inputs' encodings.
```clojure
(def the-encodings (map #(apply sorted-set (p/encode demo/encoder %)) the-inputs))
;= #'user/the-encodings
(pprint (take 10 (interleave the-inputs the-encodings)))
; ([:down 3]
;  #{0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
;    26 27 28 29 150 151 152 153 154 155 156 157 158 159 160 161 162 163
;    164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179},
;  [:up 2]
;  #{30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
;    53 54 55 56 57 58 59 120 121 122 123 124 125 126 127 128 129 130 131
;    132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148
;    149},
;  [:up 1]
;  #{30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
;    53 54 55 56 57 58 59 90 91 92 93 94 95 96 97 98 99 100 101 102 103
;    104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119},
;  [:down 0]
;  #{0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
;    26 27 28 29 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78
;    79 80 81 82 83 84 85 86 87 88 89},
;  [:down 1]
;  #{0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
;    26 27 28 29 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105
;    106 107 108 109 110 111 112 113 114 115 116 117 118 119},
;  [:up 0]
;  #{30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
;    53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75
;    76 77 78 79 80 81 82 83 84 85 86 87 88 89})
;= nil
```

Let's run the model.
```clojure
(def model-t1 (p/htm-step model demo/initial-input-val))
;= #'user/model-t1
```

You can probe into `model-t1`, similar to above.

Let's create a lazy sequence to represent the simulation.
```clojure
(def simulation
  (reductions p/htm-step model the-inputs))
(def model-t2000 (nth simulation 2000))
;= #'user/model-t2000
```

Wait a minute for it to compute. And then explore.
```clojure
(core/column-state-freqs (:r0 (:regions-map model-t2000)))
;= {:size 500, :timestep 2000, :active-predicted 25, :active 0, :predicted 16}

;; These keywords and formats may change! In fact, some already have.
;; The point is, feel free to explore.
(pprint (:prior-pred-cells (:layer-3 (:r0 (:regions-map model-t2000)))))
; #{[347 1] [188 3] [133 3] [40 3] [107 3] [311 0] [299 3] [48 1] [284 2]
;   [117 2] [284 3] [237 0] [94 2] [271 1] [227 0] [163 1] [123 2]
;   [332 0] [332 3] [227 2] [203 0] [94 1] [81 1] [127 3] [357 3] [150 1]
;   [131 1] [299 0] [10 1] [27 2] [136 1] [50 0] [103 0] [67 0] [271 3]
;   [255 1] [66 1] [311 1] [87 3] [0 2] [26 3] [147 0] [107 0] [2 1]
;   [136 0] [131 3] [237 1] [34 2] [66 3] [36 2] [67 1] [221 2] [133 1]
;   [10 3] [221 3] [373 2] [247 3]}
;= nil
(pprint (:active-cells (:layer-3 (:r0 (:regions-map model-t2000)))))
; #{[347 1] [188 3] [40 3] [284 3] [271 1] [332 3] [227 2] [203 0] [94 1]
;   [131 1] [299 0] [136 1] [50 0] [103 0] [255 1] [311 1] [87 3] [0 2]
;   [26 3] [34 2] [67 1] [221 2] [10 3] [373 2] [247 3]}
;= nil
(pprint (:burst-cols (:layer-3 (:r0 (:regions-map model-t2000)))))
; #{}
;= nil
```

Every active cell was predicted in the previous timestep (among others), so no columns were bursted.

Hopefully this page has helped you:  
1. Get an idea of where to start with Comportex  
2. See how useful it is to have visualizations like comportexviz, and not just a REPL :)